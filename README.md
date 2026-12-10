# Homelab: Proxmox, OPNsense, Kali and Metasploitable

This is my new home lab for virtualization, networking and security. It runs on an old desktop a friend gave me, which I turned into a Proxmox host. Everything in the lab sits behind its own OPNsense firewall on a separate network, so I can break things and run scans without touching my home network.

I wrote this README partly as documentation and partly as a log of what went wrong. A lot went wrong. That turned out to be the most useful part. 

Feel free to ask me any questions. I'm very knowledgeable about virtualization, as it's my area of specialization 

![OPNsense dashboard](images/01-opnsense-dashboard.png)

---

## Contents

- [What the lab does](#what-the-lab-does)
- [Hardware](#hardware)
- [Network](#network)
- [Virtual machines](#virtual-machines)
- [How I built it](#how-i-built-it)
- [Metasploitable target](#metasploitable-target)
- [Troubleshooting log](#troubleshooting-log)
- [What I learned](#what-i-learned)
- [Next steps](#next-steps)

---

## What the lab does

- **Proxmox VE** runs all the virtual machines on one physical box.
- **OPNsense** is the firewall and router for the lab. It hands out addresses, does NAT and decides what is allowed out.
- **Kali Linux** is the attacker machine.
- **Metasploitable 2** is a deliberately vulnerable target that I can scan and practise on.
- The target can be reached from Kali, but it **cannot reach the internet**. A firewall rule blocks it.

---

## Hardware

| Part | What it is |
|---|---|
| Machine | HP Pavilion h8-1055sc (old desktop) |
| CPU | Intel Core i5-2310, 4 cores, 2.9 GHz, VT-x |
| RAM | 8 GB DDR3 (2 x 4 GB, two slots still free) |
| Disk | 750 GB HDD |
| Network | One onboard gigabit port |

It is not fast, and the hard drive is the main bottleneck. A RAM upgrade to 16 GB and an SSD are next on the list.

---

## Network

The lab host has no cable to my router, so my Windows PC acts as the bridge. The PC is on Wi-Fi and shares that connection over a single Ethernet cable to the lab host using Windows Internet Connection Sharing (ICS).

```mermaid
flowchart LR
    Internet((Internet))
    Router[Home router<br/>192.168.1.0/24]
    PC["Windows PC<br/>Wi-Fi + ICS<br/>Ethernet 192.168.137.1"]

    subgraph PVE["Proxmox host 192.168.137.10"]
        vmbr0[[vmbr0<br/>192.168.137.0/24]]
        OPN["VM 100 OPNsense<br/>WAN 192.168.137.20<br/>LAN 10.10.10.1"]
        vmbr1[[vmbr1 LAB-LAN<br/>10.10.10.0/24]]
        KALI["VM 101 Kali<br/>10.10.10.171"]
        MSF["VM 102 Metasploitable<br/>10.10.10.50<br/>no internet"]
    end

    Internet --- Router -- Wi-Fi --- PC -- cable --- vmbr0
    vmbr0 --- OPN --- vmbr1
    vmbr1 --- KALI
    vmbr1 --- MSF
```

### Subnets

| Network | Subnet | Gateway | Used for |
|---|---|---|---|
| Home LAN | 192.168.1.0/24 | 192.168.1.1 | My normal network, not touched |
| Uplink | 192.168.137.0/24 | 192.168.137.1 (Windows PC) | Proxmox management and OPNsense WAN |
| Lab LAN | 10.10.10.0/24 | 10.10.10.1 (OPNsense) | Everything in the lab |

### Addresses

| Device | Address |
|---|---|
| Windows PC (Ethernet) | 192.168.137.1 |
| Proxmox host | 192.168.137.10, web UI on port 8006 |
| OPNsense WAN | 192.168.137.20 (static) |
| OPNsense LAN | 10.10.10.1, web UI only reachable from inside the lab |
| Kali | 10.10.10.171 (DHCP) |
| Metasploitable | 10.10.10.50 (static DHCP mapping) |

### Bridges in Proxmox

`vmbr0` is attached to the physical network port and carries Proxmox itself and the OPNsense WAN.

`vmbr1` has no physical port and no IP. It only exists inside Proxmox, so the only way out of the lab is through OPNsense.

---

## Virtual machines

| ID | Name | CPU | RAM | Disk | Network |
|---|---|---|---|---|---|
| 100 | opnsense | 2 cores | 2 GB | 20 GB | vmbr0 (WAN) and vmbr1 (LAN), VirtIO |
| 101 | kali | 2 cores | 3 GB | 32 GB | vmbr1, VirtIO |
| 102 | metasploitable | 1 core | 1 GB | 8 GB (IDE) | vmbr1, Intel E1000 |

Software versions: Proxmox VE 9.2, OPNsense 26.7, Kali Linux 2026.3, Metasploitable 2.

---

## How I built it

### Proxmox

I flashed the Proxmox ISO to a USB stick with Rufus, turned on VT-x in the BIOS, and installed it with a static address of `192.168.137.10`. After the install I switched from the paid enterprise repository to the free no-subscription one, updated everything and rebooted. Then I created `vmbr1` as an empty internal bridge for the lab.

### OPNsense

I downloaded the OPNsense image straight into Proxmox and gave the VM two network cards: one on `vmbr0` for WAN and one on `vmbr1` for LAN. In the console I assigned WAN to `vtnet0` and LAN to `vtnet1`, put LAN on `10.10.10.1/24` and turned on DHCP. The rest of the setup was done through the web wizard from Kali.

![Setup wizard, WAN page](images/02-opnsense-wizard-wan.png)

WAN ended up on a static address, because DHCP from Windows kept failing (see the [troubleshooting log](#4-the-lab-kept-losing-internet)). I also turned off **Block private networks** on WAN, since the WAN side is itself a private network.

![WAN with a static address](images/03-opnsense-wan-static.png)

The default LAN rule and the automatic outbound NAT were left as they were:

![LAN firewall rules](images/04-opnsense-lan-rules.png)

![Automatic outbound NAT](images/05-opnsense-source-nat.png)

### Kali

Standard install from the Kali installer ISO with the Xfce desktop. It only has a network card on `vmbr1`, so it gets its address and internet access from OPNsense.

![Kali reaching the internet through OPNsense](images/08-kali-internet-working.png)

---

## Metasploitable target

Metasploitable 2 is an intentionally broken Linux machine made for practice. It is full of old, vulnerable services, so it must never be exposed to a real network.

### Setup

Metasploitable does not come as an ISO. It comes as a VMware disk (`.vmdk`), so I downloaded it to the Proxmox host and imported it:

```bash
qm disk import 102 Metasploitable.vmdk local-lvm
```

Two things mattered here:

- **The disk has to be on IDE.** It is based on Ubuntu 8.04, which is too old for VirtIO SCSI. On SCSI it would not boot.
- **The network card has to be Intel E1000** for the same reason.

### Fixed address

In OPNsense I added a static DHCP mapping under **Services → Dnsmasq DNS & DHCP → Hosts**, so Metasploitable always gets `10.10.10.50`. A fixed address makes it possible to write a firewall rule for it.

### First scan from Kali

```bash
sudo nmap -sV 10.10.10.50 -oN metasploitable-scan.txt
```

The scan found **23 open ports** in about 12 seconds:

![nmap scan from Kali](images/09-kali-nmap-metasploitable.png)

What stands out:

| Problem | Examples from the scan |
|---|---|
| Unencrypted logins | Telnet, FTP, rsh/rlogin |
| Very old software | vsftpd 2.3.4, Samba 3.x, Apache 2.2.8, MySQL 5.0, PostgreSQL 8.3 |
| Remote access services | VNC, X11, NFS |
| An open backdoor | A "Metasploitable root shell" listening on port 1524 |

From a defender's point of view, the first finding is simply how much is exposed. A real server should only run the services it needs.

### Cutting it off from the internet

Before the block, Metasploitable could reach the internet like any other machine in the lab:

![Metasploitable could reach the internet](images/10-metasploitable-ping-before-block.png)

I added a rule on the LAN interface in OPNsense:

| Field | Value |
|---|---|
| Action | Block |
| Source | 10.10.10.50 |
| Destination | any |
| Log | on |

My first attempt did nothing, because the rule ended up below the default allow rule (see [troubleshooting](#7-the-block-rule-did-nothing)):

![Block rule in the wrong place](images/11-block-rule-wrong-order.png)

After moving it to the top and applying, Metasploitable could no longer get out:

![Metasploitable blocked](images/12-metasploitable-blocked.png)

Kali can still reach it, because the firewall lets replies to connections that Kali starts back in.

| Test | Result |
|---|---|
| Kali → 10.10.10.50 | Works |
| Kali → internet | Works |
| Metasploitable → internet | Blocked, 100% packet loss |

---

## Troubleshooting log

### 1. No cable to the router

Proxmox does not work well over Wi-Fi, and there is no cable run to the router. I solved it by sharing the Windows PC's Wi-Fi to its Ethernet port with ICS and running one cable between the two computers. Windows always puts its Ethernet side on `192.168.137.1`, so Proxmox got a static address in that range.

### 2. WAN and LAN swapped in OPNsense

After installing, OPNsense had put LAN on the uplink and WAN on the lab bridge, so WAN had no address. I reassigned the interfaces from the console menu.

### 3. Kali stuck at "Booting from Hard Disk..."

The boot loader had not been installed. I booted the Kali ISO in rescue mode, reinstalled GRUB to `/dev/sda`, removed the ISO and fixed the boot order.

### 4. The lab kept losing internet

This was the biggest one. OPNsense WAN kept ending up without an IPv4 address, and the whole lab went offline.

- `ipconfig` on Windows showed that the Ethernet port sometimes lost `192.168.137.1` after ICS was turned off and on.
- `ping 8.8.8.8` from the Proxmox host also failed, which proved the problem was before OPNsense, not in it.

What fixed it:

1. Restarting ICS properly: turn sharing off, restart the ICS service, turn sharing on again, and check `ipconfig`.
2. Giving OPNsense WAN a **static address** (`192.168.137.20`) and a manual gateway (`192.168.137.1`) instead of relying on ICS DHCP.
3. Turning off **gateway monitoring**. Windows Firewall can drop ping, and OPNsense would otherwise mark the gateway as down.

![Proxmox reaching the internet again](images/07-proxmox-internet-test.png)

### 5. DNS worked, but nothing else did

From Kali, `google.com` resolved, but `ping` and `curl` hung. I tested layer by layer:

| Test | Result | What it told me |
|---|---|---|
| OPNsense ping 8.8.8.8 from WAN | OK | The firewall has internet |
| OPNsense ping 8.8.8.8 from LAN | OK | NAT works |
| Outbound NAT rules | Present | NAT config is fine |
| LAN rules | Default allow present | Rules are fine |
| Kali `ip route` | Default via 10.10.10.1 | Kali is fine |

![Ping diagnostics from OPNsense](images/06-opnsense-ping-diagnostics.png)

The fix was to apply the pending changes and reset the firewall **state table**. Old connection states from when WAN was broken were still there after the switch to a static address.

DNS was misleading. Kali asks OPNsense directly on the same subnet, which needs neither routing nor NAT, so it worked even while everything else was broken.

### 6. Metasploitable would not boot

Proxmox attached the imported disk as SCSI. Metasploitable is too old for that. I detached the disk, added it again as IDE 0 and set it as the only boot device.

### 7. The block rule did nothing

I created the block rule, but Metasploitable could still ping the internet. The rule was at the **bottom** of the list. OPNsense checks rules from the top, and with "Quick" turned on, the first rule that matches wins. The default allow rule matched first, so the block was never reached. Moving the block rule to the top fixed it.

### 8. Smaller things

- **nmap failed with "Operation not permitted".** A normal user cannot send raw packets. Running it with `sudo` fixed it.
- **Wrong characters in the web console.** The Proxmox web console and the VMs used different keyboard layouts, so special characters came out wrong. I reset passwords to letters and digits only.
- **The lab host seemed to switch itself off.** It was the new monitor going to sleep on "no signal". The one real outage was a loose network cable.

---

## What I learned

- **Test one layer at a time.** Hypervisor, then firewall, then client. Every layer that works rules out the ones below it.
- **"DNS works" does not mean "the internet works".**
- **Rule order matters.** A correct rule in the wrong place does nothing.
- **Firewalls remember old connections.** After big changes, reset the states before deciding a rule is wrong.
- **Windows ICS is fragile.** Static addresses on the lab side made it much more stable.
- **Check the cable first.** Two of my outages were physical.
- **Old systems need old hardware settings.** IDE and E1000 for Metasploitable.

---

## Next steps

- [ ] Snapshots of all three VMs in a working state
- [ ] Start OPNsense automatically and before the other VMs
- [ ] Separate attacker and target onto different segments
- [ ] Work through the Metasploitable services with structured material (Metasploit Unleashed, TryHackMe)
- [ ] RAM upgrade to 16 GB and an SSD
- [ ] Windows Server with Active Directory
- [ ] Wazuh as a SIEM, to detect the scans and attacks I run from Kali

---

*Built and documented by Lawer Younes.*
