# Lab 1: Installation and discovery of the Proxmox hypervisor

| | |
|---|---|
| **Course** | Network administration, lab sessions (EPHEC, 3TI) |
| **Group** | 27 |
| **Authors** | Jérémie Nsenda, Oumou Fofana |
| **Date written** | 10 October 2026 |
| **Version** | 1.0 |

> **Purpose of this document:** to describe, step by step, how group 27's infrastructure was built: a pfSense firewall, a Proxmox VE hypervisor and a first Debian virtual machine. Each step explains **what we do**, **why we do it** and **how to check** that it works. The problems we ran into and their solutions are listed in section 7.

---

## Table of contents

1. [Introduction](#1-introduction)
2. [Infrastructure and addressing plan](#2-infrastructure-and-addressing-plan)
3. [Accessing the infrastructure](#3-accessing-the-infrastructure)
4. [pfSense firewall](#4-pfsense-firewall)
5. [Proxmox VE hypervisor](#5-proxmox-ve-hypervisor)
6. [Deploying the Debian VM](#6-deploying-the-debian-vm)
7. [Problems encountered and solutions](#7-problems-encountered-and-solutions)
8. [Progress and conclusion](#8-progress-and-conclusion)
9. [References](#9-references)

---

## 1. Introduction

**Proxmox VE** is a type 1 (*bare metal*) hypervisor: it is installed directly on the machine and runs virtual machines (VMs). It is built on **KVM** and **Debian**, with a web management interface [2]. It can therefore also be managed from the command line, with the usual Debian commands and Proxmox's own tools (`pvesh`, `pvesm`, `qm`) [2][3].

In this first lab [1], we set up:

- a **pfSense firewall**, which acts as the router between our networks and the Internet [5];
- a first **Proxmox hypervisor**;
- an **isolated network for our VMs**, using a VLAN;
- a **Debian VM** with Internet access. This is the success criterion for the lab.

Our firewall and hypervisors are themselves VMs, hosted on EPHEC's shared Proxmox infrastructure (`hyp-01.lab.ephec-ti.be`). We call these the "physical hypervisors".

---

## 2. Infrastructure and addressing plan

### 2.1 Network diagram

<img width="1650" height="1080" alt="fig01-network-diagram" src="https://github.com/user-attachments/assets/8c84f4b1-55b8-43f3-a54d-b418993fcfe7" />
<img width="1650" height="1080" alt="fig01-schema-reseau" src="https://github.com/user-attachments/assets/2df5b5e8-2393-4ac8-af26-873e38fda3bf" />


*Figure 1: network diagram of group 27's infrastructure (drawn by us from the lab instructions [1]).*

As **figure 1** shows, three layer-2 zones are used in this lab:

| L2 zone | Role | Subnet |
|---|---|---|
| **stuWan** | Internet access for the firewall | 172.31.90.0/24 |
| **stuMgm** | Management network: the firewall and hypervisor are managed from the jump server | 172.31.80.0/24 |
| **stuVmNet** | VM network, shared by all groups. Our traffic is isolated in **VLAN 270** | 10.27.0.0/24 |

The **stuMig** and **stuSAN** zones will be used in the next lab (a two-hypervisor cluster).

### 2.2 How the addresses are worked out

The lab instructions [1] write addresses using **GID** (*Group ID*). For us, GID = **27**:

| Notation in the instructions | Meaning | Group 27 |
|---|---|---|
| `GID` | the group number | 27 |
| `2GID` | a "2" placed in front of the group number | 227 |
| `GID0` | the group number followed by a "0" | 270 |

### 2.3 Addressing plan

| Device / interface | Address | Gateway / DNS | Source in the instructions [1] |
|---|---|---|---|
| pfSense, WAN (vtnet0) | 172.31.90.27/24 | 172.31.90.254 | p. 4-5 |
| pfSense, MGM (vtnet1) | 172.31.80.227/24 | - | p. 6 |
| pfSense, VLAN 270 on vtnet2 (OPT2) | 10.27.0.254/24 | - (this is the VMs' gateway) | p. 8 and 15 |
| VM DHCP range | 10.27.0.100 to 10.27.0.200 | 10.27.0.254 | our choice |
| Proxmox hyps2701 (vmbr0) | 172.31.80.27/24 | 172.31.80.254 | p. 12 |
| Hypervisor FQDN | hyps2701.lab.ephec-ti.be | - | p. 12 |
| Temporary test IP (vmnets.270) | 10.27.0.253/24 | - | p. 15 |
| VM VLAN ID | 270 | - | p. 6 |

### 2.4 Network card inventory

| VM | Card | MAC address | Bridge | Name in the guest OS |
|---|---|---|---|---|
| fwns2701 (pfSense) | net0 | BC:24:11:AF:EF:01 | stuWan | vtnet0 → **WAN** |
| fwns2701 | net1 | BC:24:11:45:F5:81 | stuMgm | vtnet1 → **LAN/MGM** |
| fwns2701 | net2 | BC:24:11:10:5B:79 | stuVmNet | vtnet2 → **OPT1/VMNet** |
| hyps2701 (Proxmox) | net0 | BC:24:11:04:54:B9 | stuMgm | ens18 → **vmbr0** |
| hyps2701 | net1 | BC:24:11:23:22:BB | stuVmNet | ens19 → **vmnets** |
| hyps2701 | net2 | BC:24:11:64:FC:89 | stuMig | (next lab) |
| hyps2701 | net3 | BC:24:11:71:84:76 | stuSan (MTU 9000) | (next lab) |

> **Why write down the MAC addresses?** During installation, pfSense and Proxmox show the network cards under generic names (vtnet0, ens18…). Only the MAC address tells you for sure which card is connected to which network. This is the main source of mistakes in this lab.

---

## 3. Accessing the infrastructure

We use two access points:

1. **The shared Proxmox interface**, `https://hyp-01.lab.ephec-ti.be`, with the group account `stu27`. It gives access to our three VMs (4271 hyps2701, 4272 hyps2702 and 4273 fwns2701) and to their **console**, which is their "screen".
2. **The jump server**, a machine on the stuMgm management network that can reach the management interfaces of our firewall and hypervisor. We connect to it over RDP on `193.190.65.82`, through EPHEC's VDI.

> ⚠️ According to the instructions, groups 26 to 30 use port **33896**. This port did not respond, so we used port **33893**, which leads to the jump server `jmps0003` (see section 7).

---

## 4. pfSense firewall

The **fwns2701** firewall routes traffic between our networks and the Internet. For now it only acts as a router. It will be hardened in the security labs.

### 4.1 Preparation: identifying the network cards

In `hyp-01` → VM **4273 (fwns2701)** → **Hardware** tab, we wrote down the MAC address and bridge of each network card (**figure 2**).

<img width="1454" height="520" alt="fig02-fwns2701-materiel" src="https://github.com/user-attachments/assets/4744dc73-c7a8-4d4d-ab95-72293701bada" />


*Figure 2: hardware configuration of the fwns2701 VM. net0 is on stuWan, net1 on stuMgm and net2 on stuVmNet.*

### 4.2 Installing pfSense

1. Start the fwns2701 VM and open the **Console** tab.
2. In the installer, select the card with MAC `bc:24:11:af:ef:01` (vtnet0) as **WAN** and give it a static configuration: `172.31.90.27/24`, with `172.31.90.254` as gateway and DNS. The installer needs Internet access to download pfSense.
3. No LAN interface is needed during installation. Choose **Install pfSense CE**, keep the default options and let the machine reboot.

> 📷 **Screenshot to add:** the WAN configuration screen in the installer.

### 4.3 Assigning the interfaces (console)

After the reboot, we use option **1) Assign Interfaces** in the console menu:

- Set up VLANs now? → `n` (the VLAN will be created later from the web interface);
- WAN → `vtnet0`, LAN → `vtnet1`, Optional 1 → `vtnet2`.

<img width="902" height="504" alt="fig03-pfsense-assign-interfaces" src="https://github.com/user-attachments/assets/09562fe7-67ed-4c60-8308-6588dda20779" />


*Figure 3: interface assignment. WAN → vtnet0, LAN → vtnet1, OPT1 → vtnet2.*

**Figure 3** shows the summary before confirming. We check each name against the MAC addresses from figure 2.

### 4.4 IP addressing (console)

We use option **2) Set interface(s) IP address** for each interface:

| Prompt | WAN | LAN (management) |
|---|---|---|
| IPv4 address | `172.31.90.27/24` | `172.31.80.227/24` |
| Gateway | `172.31.90.254`, and yes to default gateway | none (Enter) |
| IPv6 | no | no |
| DHCP server | **no** | **no** |
| Revert to HTTP | no | no |

> **Why no DHCP here?** The instructions explicitly forbid it ("DO NOT ENABLE DHCP ANYWHERE", p. 5). The stuWan and stuMgm networks are **shared** by all groups: a DHCP server there would hand out addresses to other groups' machines and disrupt the whole lab.

<img width="902" height="504" alt="fig04-pfsense-ip-wan" src="https://github.com/user-attachments/assets/e1e10cf8-3df9-4cc7-8fd7-35891acc4014" />


*Figure 4: WAN configured as 172.31.90.27/24, gateway 172.31.90.254, no DHCP.*

<img width="902" height="504" alt="fig05-pfsense-menu-console" src="https://github.com/user-attachments/assets/f0f5dbb4-2057-4148-b917-4e8a62abb4d7" />


*Figure 5: final state in the console. WAN is 172.31.90.27/24, LAN is 172.31.80.227/24, OPT1 is on vtnet2 (no IP).*

**Figure 5** confirms that the addresses are applied. Option **3) Reset admin account and password**, visible in this menu, was used in section 7.

### 4.5 Web interface access and first test

From the jump server, we first check that the firewall answers on the management network (**figure 6**):

```bash
ping 172.31.80.227
```

<img width="1247" height="395" alt="fig06-ping-rebond-pfsense" src="https://github.com/user-attachments/assets/54bf7b35-585e-4d13-b5f8-dfb65d9b0510" />


*Figure 6: the jump server (jmps0003) reaches pfSense's management interface, with 0% packet loss.*

We then open `https://172.31.80.227` in the jump server's browser, accept the (self-signed) certificate warning and log in with the `admin` account.

### 4.6 Renaming the interfaces

In pfSense, the interface called "LAN" is actually our **management** interface. To avoid confusion [1]:

- **Interfaces → LAN**: Description `MGM`, then **Save** and **Apply Changes**;
- **Interfaces → OPT1**: tick **Enable**, Description `VMNet`, IPv4 Configuration Type `None`, then **Save** and **Apply Changes**.

### 4.7 Creating VLAN 270 and the VM interface

**Why a VLAN?** The stuVmNet zone is shared by all groups. VLAN 270 creates a logical network that belongs only to us: our VMs do not see other groups' traffic, and vice versa [6].

1. **Interfaces → Assignments → VLANs → + Add**: Parent interface `vtnet2`, VLAN Tag `270`, Description `VLAN270-VMs`, then **Save**.
2. **Interfaces → Assignments**, *Available network ports* row: select `VLAN 270 on vtnet2`, then **+ Add**. The **OPT2** interface is created (**figure 7**).
3. Click **OPT2**: tick **Enable**, IPv4 Configuration Type `Static IPv4`, address `10.27.0.254` / `24`, Upstream gateway `None`, then **Save** and **Apply Changes** (**figure 8**).

<img width="1740" height="550" alt="fig07-pfsense-assignments" src="https://github.com/user-attachments/assets/f37a928a-a1a4-41a1-906c-2b7d34256da7" />


*Figure 7: final assignment. WAN (vtnet0), MGM (vtnet1), VMNet (vtnet2) and OPT2 (VLAN 270 on vtnet2).*

<img width="1740" height="784" alt="fig08-pfsense-opt2-ip" src="https://github.com/user-attachments/assets/b3265997-d68f-46aa-b98c-a9c7b685d209" />


*Figure 8: static IPv4 configuration of the OPT2 interface (VLAN 270), address 10.27.0.254/24, no upstream gateway.*

The address `10.27.0.254` will be our VMs' **default gateway**. "Upstream gateway" stays on `None` because OPT2 is an internal network, not a way out to the Internet.

### 4.8 Firewall rule

By default, pfSense **blocks** all incoming traffic on a new interface. Without a rule, our VMs would have no access at all. In **Firewall → Rules → OPT2 → Add**:

| Field | Value |
|---|---|
| Action | Pass |
| Address Family | IPv4 |
| Protocol | **Any** |
| Source / Destination | Any / Any |
| Description | allow any |

<img width="1740" height="482" alt="fig09-pfsense-regle-opt2" src="https://github.com/user-attachments/assets/0e68abaa-05b5-45cd-8e57-5e4800d39a2c" />


*Figure 9: "allow any" rule on the OPT2 interface, applied successfully.*

> **Watch the Protocol field:** it must be **Any**. With `TCP` only, the VMs' DNS queries (UDP) and pings (ICMP) would be blocked, and the Debian VM would have no Internet access.

### 4.9 DHCP server for the VMs

**Services → DHCP Server → OPT2**: tick **Enable**, set the range from `10.27.0.100` to `10.27.0.200`, leave DNS and Gateway empty (pfSense then hands out its own address, 10.27.0.254), and click **Save**.

Here, unlike in section 4.4, DHCP is **intended**: VLAN 270 belongs only to us, so it does not affect any other group.

> 📷 **Screenshot to add:** the Services → DHCP Server → OPT2 page.

### 4.10 Validating pfSense

| Test | Command / menu | Expected result | Status |
|---|---|---|---|
| Management reachable | `ping 172.31.80.227` from the jump server | replies | ✅ (figure 6) |
| pfSense has Internet | **Diagnostics → Ping** → `www.google.com` | replies | 📷 screenshot to add |
| VLAN works | see section 5.7 | - | - |

---

## 5. Proxmox VE hypervisor

### 5.1 Preparation

In `hyp-01` → VM **4271 (hyps2701)** → **Hardware** (**figure 10**):

- **virtio0 (8 GB)**: Proxmox system disk;
- **virtio1 and virtio2 (16 GB each)**: the two disks for the future ZFS pool;
- **net0** (stuMgm) for management and **net1** (stuVmNet) for the VM network.

<img width="1560" height="550" alt="fig10-hyps2701-materiel" src="https://github.com/user-attachments/assets/e91a64bd-45fe-44fe-be6b-8dbd6370c503" />


*Figure 10: hardware configuration of hyps2701. Three disks (8, 16 and 16 GB) and four network cards.*

### 5.2 Installing Proxmox VE

1. Start hyps2701, open the **Console** and choose **Install Proxmox VE (Graphical)**.
2. **Target disk**: the **8 GB** disk (virtio0). The two 16 GB disks are kept for ZFS.
3. Country `Belgium`, time zone `Europe/Brussels`, keyboard `Belgian`, then the root password.
4. **Management network**: the card with MAC `BC:24:11:04:54:B9` (stuMgm), FQDN `hyps2701.lab.ephec-ti.be`, address `172.31.80.27/24`, and `172.31.80.254` as gateway and DNS.
5. The low disk space warning can be ignored, as the instructions say [1].

> 📷 **Screenshot to add:** the installer's "Management Network Configuration" screen.

### 5.3 Administration: web interface or command line

The Proxmox web interface is normally available at `https://172.31.80.27:8006` [2]. From the jump server we used (jmps0003), **ping** to 172.31.80.27 works, but **port 8006** is unreachable ("The connection has timed out").

We therefore did the configuration **from the command line**, in the hyps2701 console (`hyp-01` → VM 4271 → Console, logged in as `root`). The web interface calls the same API as the `pvesh` command [3], so the result is identical.

### 5.4 "vmnets" bridge for the VM network

A **Linux bridge** is a virtual switch: connecting a VM's network card to a bridge is like plugging a cable into a switch [4]. The `vmnets` bridge must be:

- **without an IP address**, because the hypervisor has nothing to do on this network;
- **VLAN-aware**, so it can carry VLAN 270;
- **connected to the stuVmNet physical card** (ens19), so traffic can leave the hypervisor and reach pfSense.

```bash
ip -br link                                    # lists the cards and their MACs: ens19 = BC:24:11:23:22:BB (stuVmNet)
pvesh create /nodes/hyps2701/network --iface vmnets --type bridge \
      --bridge_ports ens19 --bridge_vlan_aware 1  # creates the bridge
pvesh set /nodes/hyps2701/network              # applies the network configuration
ip -br link show vmnets                        # check: vmnets must be UP
```

Web interface equivalent: *System → Network → Create → Linux Bridge*, then **Apply Configuration**.

> 📷 **Screenshot to add:** the output of `ip -br link` and `cat /etc/network/interfaces`.

### 5.5 Mirrored ZFS pool for the VM disks

**RAID 1 (mirror)** writes the same data to both disks: if one fails, the VMs stay available [7].

```bash
lsblk                                              # finds the disks: vda (8G, system), vdb and vdc (16G, empty)
zpool create -f vmdata mirror /dev/vdb /dev/vdc    # creates the mirrored ZFS pool
pvesm add zfspool vmdata --pool vmdata --content images,rootdir   # registers it as Proxmox storage
zpool status vmdata                                # check: mirror-0, disks ONLINE
pvesm status                                       # check: vmdata "active"
```

Web interface equivalent: *Disks → ZFS → Create: ZFS*, with RAID level *Mirror*.

> 📷 **Screenshot to add:** the output of `zpool status vmdata`.

### 5.6 Debian ISO image

The `local` storage keeps ISOs in `/var/lib/vz/template/iso`. We use Debian's **netinst** version, which is lighter, because disk space is limited [8]:

```bash
cd /var/lib/vz/template/iso
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso
ls -lh
```

### 5.7 Validating the VLAN from the hypervisor

We **temporarily** connect the hypervisor to VLAN 270 to check that it can reach pfSense. These commands are not saved in the configuration: they disappear on reboot.

```bash
bridge vlan add dev vmnets vid 270 self                      # allows VLAN 270 on the bridge
ip link add link vmnets name vmnets.270 type vlan id 270     # creates the VLAN interface (vmnets.GID0)
ip addr add 10.27.0.253/24 dev vmnets.270                    # test IP
ip link set vmnets.270 up
ping -c 4 10.27.0.254                                        # must reply: pfSense through VLAN 270
ip link del vmnets.270                                       # removes the test IP after validation
```

> **Why remove the IP?** An IP on an interface makes the hypervisor reachable from that network, which exposes it for no reason. Good practice is not to put IPs on non-technical networks [1].

> 📷 **Screenshot to add:** the result of `ping -c 4 10.27.0.254`.

---

## 6. Deploying the Debian VM

We create the VM with the settings from the instructions [1], in a single command [3]:

```bash
qm create 100 --name debian27 --memory 1024 --cores 1 --ostype l26 \
   --virtio0 vmdata:8 \
   --net0 virtio,bridge=vmnets,tag=270,firewall=0 \
   --cdrom local:iso/debian-13.1.0-amd64-netinst.iso \
   --boot order='virtio0;ide2'
qm config 100        # checks the configuration
```

| Option | Role | Instruction it follows |
|---|---|---|
| `--virtio0 vmdata:8` | 8 GB disk, VirtIO Block, on the ZFS pool | "8 GB, VirtIO Block" |
| `--net0 …bridge=vmnets,tag=270` | network card in VLAN 270 | "same VLAN tag as the firewall" |
| `firewall=0` | Proxmox firewall disabled on the card | "disable the firewall" |
| `--cdrom …netinst.iso` | installation ISO | "attach the ISO" |

Debian is then installed from the VM's console: text-mode install, network over **DHCP** (expected address `10.27.0.1xx`), guided partitioning on the whole disk, no desktop environment.

**Success criterion:** the VM has full Internet access.

```bash
ip a                      # expected: 10.27.0.1xx/24 (from pfSense's DHCP)
ping -c 4 10.27.0.254     # expected: replies (the gateway through VLAN 270)
ping -c 4 www.google.com  # expected: replies (Internet and DNS work)
```

> 📷 **Screenshots to add:** `qm config 100`, then `ip a` and both pings inside the VM.

---

## 7. Problems encountered and solutions

| # | Problem | Cause | Solution |
|---|---|---|---|
| 1 | RDP to `193.190.65.82:33896` (the port for groups 26 to 30) fails | Jump server unavailable or wrongly forwarded | Used port **33893** (jmps0003). Reported to the teacher |
| 2 | pfSense's `admin` password is rejected | Password unknown after installation | fwns2701 console → option **3) Reset admin account and password** (figure 5), which restores `admin / pfsense`. Change this password afterwards |
| 3 | `https://192.31.80.27:8006`: *connection timed out* | Typo: 192 instead of **172** | Copy the address from the addressing plan (section 2.3) |
| 4 | `https://172.31.80.27:8006`: *connection timed out*, although ping works | The jump server we used (33893) probably does not let port 8006 through to our network | Configuration done from the command line (sections 5.4 to 6). Waiting for access through jump server 33896 |
| 5 | `Test-NetConnection`: *command not found* | The jump server runs **Linux**, not Windows | Use the Linux equivalents (`ping`, `curl -k https://…:8006`) |
| 6 | Risk: wrong card chosen during installation | The vtnetX / ensX names do not show which network a card is connected to | Always check the **MAC address** (section 2.4) |
| 7 | Risk: the VM has an IP but no Internet | Firewall rule limited to TCP, or wrong OPT2 gateway | Protocol = **Any** (section 4.8) and OPT2 set to **10.27.0.254/24** (section 4.7) |
| 8 | Risk: `zpool create` reports "in use" | Wrong disk chosen (the system disk) | Run `lsblk` and use the two disks **with no partitions** (vdb, vdc) |

---

## 8. Progress and conclusion

| Step | Status |
|---|---|
| pfSense installation and configuration (WAN, MGM, VLAN 270, rule, DHCP) | ✅ done |
| Access to pfSense from the jump server | ✅ done (figure 6) |
| Proxmox VE installation on hyps2701 | ✅ done |
| vmnets bridge, ZFS pool, ISO, VLAN validation | 🔄 in progress (command line) |
| Debian VM with Internet access | ⏳ to do |

This lab showed us how a hypervisor connects VMs to the network (**Linux bridges**), how to isolate several groups' traffic on the same physical network (**VLANs**) and what role the firewall plays as a gateway. Above all, we learned how important it is to **check MAC addresses** and **keep the addressing plan up to date**: both saved us from several mistakes.

---

## 9. References

[1] S. Halin, *Network administration: Lab courses. Installation and discovery of the Proxmox hypervisor*, EPHEC, 2026 (lab instructions).

[2] Proxmox Server Solutions GmbH, *Proxmox VE Administration Guide*. https://pve.proxmox.com/pve-docs/pve-admin-guide.html

[3] Proxmox Server Solutions GmbH, *qm(1) and pvesh(1): command manuals*. https://pve.proxmox.com/pve-docs/qm.1.html, https://pve.proxmox.com/pve-docs/pvesh.1.html

[4] Proxmox Wiki, *Network Configuration*. https://pve.proxmox.com/wiki/Network_Configuration

[5] Netgate, *pfSense Plus and CE Documentation*. https://docs.netgate.com/pfsense/en/latest/

[6] Netgate, *Virtual LANs (VLANs)*. https://docs.netgate.com/pfsense/en/latest/vlan/index.html

[7] Proxmox Wiki, *ZFS on Linux*. https://pve.proxmox.com/wiki/ZFS_on_Linux

[8] Debian, *Debian netinst CD images*. https://www.debian.org/CD/netinst/
