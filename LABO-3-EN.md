Network Administration — Lab 3: Active Directory

**Group 27** — Jérémie Nsenda, Oumou Fofana
**Date:** 22 November 2026
**Environment:** Proxmox VE 9.2 (cluster-27, node hyps2701), pfSense, Windows Server 2025 Standard (Desktop Experience)

---

## 1. Goal

Install two **Windows Server 2025** machines in two different subnets. The first one becomes the **domain controller** of the `g27.lab` domain (AD DS, DNS, DHCP). On it we create **organizational units**, a **user** and a **group**. The second server is then **joined** to the domain, and three **GPOs** are applied: time synchronization (NTP), password complexity and Remote Desktop (RDP) access for the `students` group.

## 2. Addressing plan

| Item | DC27-01 (VM 102) | CLI27-01 (VM 100) |
|---|---|---|
| Role | domain controller | member server (client) |
| VLAN | 270 | 271 |
| IP address | 10.27.0.20/24 | 10.27.1.10/24 |
| Gateway (pfSense) | 10.27.0.254 | 10.27.1.254 |
| DNS | 127.0.0.1 (itself) | 10.27.0.20 (the DC) |

- Domain: **g27.lab**, NetBIOS name **G27**
- pfSense: OPT2 = VLAN 270 (10.27.0.254/24), OPT3 = VLAN 271 (10.27.1.254/24), with a "Pass any → any" rule on OPT3
- Hardware of both VMs: 4 GiB RAM, 2 cores, q35 machine, OVMF (UEFI) BIOS, VirtIO SCSI single controller, 40 GB disk and EFI disk on **san-lvm**, VirtIO network card on the `vmnets` bridge

## 3. Prerequisites

### 3.1 Storage for the ISO files
The local ZFS storage of hyps2701 was replaced by a **Directory** storage named `isos`, holding the **Windows Server 2025** ISO (≈ 5.6 GB) and the **virtio-win drivers** ISO (≈ 837 MB). Before that, the disk of VM 100 was moved to `san-lvm` (Disk Action → Move Storage) so the VM would not be lost.

### 3.2 Second subnet
In pfSense, VLAN **271** was created on the same parent interface as VLAN 270 and assigned to the **OPT3** interface (10.27.1.254/24), with a firewall rule allowing the traffic.

## 4. Installing Windows Server 2025

Each VM has two CD drives: the Windows ISO (ide2) and the virtio-win ISO (ide0).

1. At boot, press a key to start from the DVD ("Press any key to boot from CD").
2. Choose the **Standard (Desktop Experience)** edition.
3. At the "Where do you want to install Windows?" step, **no disk is listed**: Windows has no driver for the VirtIO SCSI controller. 

<img width="1549" height="734" alt="tp3-01-disque-introuvable" src="https://github.com/user-attachments/assets/759b910c-a9de-4084-ba69-acac2b7e0bd6" />

4. **Load Driver** → `D:\vioscsi\2k25\amd64` → *Red Hat VirtIO SCSI pass-through controller* → Install. The 40 GB disk appears.  

<img width="1434" height="675" alt="tp3-02-pilote-vioscsi" src="https://github.com/user-attachments/assets/c8ef4541-f2db-4bda-89a4-f10ccea53d7b" />

5. After installation, run **virtio-win-guest-tools.exe** from the virtio-win CD to install the other drivers, including the network card. Without it, Windows sees no network adapter.  

<img width="1524" height="779" alt="tp3-06-aucune-carte-reseau" src="https://github.com/user-attachments/assets/29235f26-0855-4422-bba6-4831c2c23b84" />


## 5. Domain controller configuration (DC27-01)

### 5.1 Before promotion
- Computer name: **DC27-01**
- Time zone: (UTC+01:00) Brussels
- Static IP: 10.27.0.20/24, gateway 10.27.0.254

### 5.2 Installed roles
Server Manager → Manage → Add Roles and Features:
- **AD DS** (Active Directory Domain Services)
- **DNS Server**
- **DHCP Server**

### 5.3 Promotion to domain controller
- New forest, root domain **g27.lab**
- DNS and Global Catalog checked, DSRM password set
- NetBIOS name: **G27**

### 5.4 Check
The command passes every test ("passed test").  

<img width="1793" height="718" alt="tp3-07-dcdiag" src="https://github.com/user-attachments/assets/5817a1fc-b12b-415c-b85e-491182097cea" />

### 5.5 DHCP
The DHCP role was authorized in Active Directory ("Complete DHCP configuration"). The client uses a static IP, which is the simple solution allowed by the assignment. 

<img width="1618" height="729" alt="tp3-08-console-dhcp" src="https://github.com/user-attachments/assets/ff7bb5eb-c641-4adc-9bb2-ab1334cdcac5" />


## 6. Managing Active Directory (ADUC)

In **Active Directory Users and Computers**:

- Three organizational units under `g27.lab`: **Users27**, **Groups** and **Computers27**.
- The names `users` and `Computers` are rejected ("a name that is already in use"): they are already the names of the **default containers** `CN=Users` and `CN=Computers`, and AD is not case-sensitive. The OUs were therefore named **Users27** and **Computers27**.  

<img width="1804" height="747" alt="tp3-09-erreur-ou-users" src="https://github.com/user-attachments/assets/e1cf7a30-f46d-4eb7-9fee-a5187deb8e2a" />


- User **Jeremie Nsenda** (logon `jnsenda`) in the Users27 OU.
- Group **students** (security, global) in the Groups OU, with `jnsenda` as a member. 

<img width="1919" height="854" alt="tp3-10-ou-et-groupe-students" src="https://github.com/user-attachments/assets/c858394f-08dd-4375-80ce-5f9ba48bfd83" />


## 7. The client (CLI27-01)

1. Network card of VM 100: bridge `vmnets`, **tag 271**. 

<img width="1888" height="907" alt="tp3-12-client-vlan-271" src="https://github.com/user-attachments/assets/ab2f2096-f71f-4ba3-af0a-c5896f04bbd1" />


2. Installation of the virtio drivers, then static IP 10.27.1.10/24, gateway 10.27.1.254, **DNS 10.27.0.20**. 

<img width="1508" height="749" alt="tp3-14-ipconfig-client" src="https://github.com/user-attachments/assets/3f932a59-36b1-492b-9a35-be5f83c41469" />


3. Domain join: Server Manager → Local Server → computer name → Change → Domain **g27.lab**, domain **Administrator** credentials, then restart.
4. Logon with the domain account: `whoami` returns **g27\jnsenda**. 

<img width="942" height="480" alt="tp3-18-whoami-jnsenda" src="https://github.com/user-attachments/assets/b6e02b32-495f-4ad7-bdf6-3b76fdc9965b" />


## 8. The GPOs

The GPOs were created on the DC with **Group Policy Management** (`gpmc.msc`): right-click the location → *Create a GPO in this domain, and Link it here* → *Edit*.

### 8.1 NTP
- **NTP - DC**, linked to the *Domain Controllers* OU: Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers:
  - *Configure Windows NTP Client*: Enabled, NtpServer `10.27.0.254,0x9`, Type **NTP**
  - *Enable Windows NTP Client*: Enabled
  - *Enable Windows NTP Server*: Enabled
- **NTP - Membres**, linked to `g27.lab`: *Configure Windows NTP Client* with type **NT5DS** (members follow the domain hierarchy) and *Enable Windows NTP Client*: Enabled.

Principle: the DC takes its time from pfSense and serves it again, and member machines take their time from the DC.

When the screenshot was taken, after `gpupdate /force` and a restart of the `w32time` service, `w32tm /query /source` still showed `time.windows.com,0x9`: the time service had not yet picked up the GPO (see section 10).  

<img width="1258" height="664" alt="tp3-19-w32tm-dc" src="https://github.com/user-attachments/assets/19cc1f56-3079-4b49-be1b-74f6e56159c5" />


### 8.2 Password complexity
The password policy for domain accounts must be linked to the domain root, so the **Default Domain Policy** was edited: Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy.

| Setting | Value |
|---|---|
| Enforce password history | 24 passwords |
| Maximum password age | 90 days |
| 
<img width="1394" height="802" alt="tp3-20-gpo-mots-de-passe" src="https://github.com/user-attachments/assets/f8dbca5a-fe9f-449a-b2bf-3202f53412e7" />
 | 12 characters |
| Password must meet complexity requirements | Enabled |

<img width="1394" height="802" alt="tp3-20-gpo-mots-de-passe" src="https://github.com/user-attachments/assets/d54db594-0818-432f-a74a-0e60771f7da5" />


### 8.3 RDP for the students group
GPO **RDP Students**, linked to the **Computers27** OU, where the CLI27-01 computer account was moved:

1. *Allow users to connect remotely by using Remote Desktop Services*: Enabled (Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections).
2. Firewall: predefined inbound rule **Remote Desktop** allowed (Windows Defender Firewall with Advanced Security → Inbound Rules).
3. Preferences → Control Panel Settings → Local Users and Groups → local group **Remote Desktop Users (built-in)**, action *Update*, member **G27\students**.  

<img width="1904" height="904" alt="tp3-21-gpo-rdp-groupe-local" src="https://github.com/user-attachments/assets/adc2094e-6dfe-4d60-b81a-768454643217" />

Test: `gpupdate /force` and `gpresult /r` on CLI27-01, then an `mstsc` connection to `CLI27-01.g27.lab` with the `jnsenda` account.

## 9. Answers to the questions

### 9.1 What does "FSMO" stand for?
**Flexible Single Master Operation**, also called **operations master**. In AD, domain controllers are **multi-master**: all of them accept changes. Some operations cannot tolerate conflicts, though, and must be handled by **a single DC**: these are the **5 FSMO roles**.
- Per **forest**: **Schema Master** (schema changes) and **Domain Naming Master** (adding and removing domains).
- Per **domain**: **RID Master** (hands out the RID pools that make SIDs unique), **PDC Emulator** (passwords, reference time, GPOs) and **Infrastructure Master** (references to objects in other domains).

"Flexible", because these roles can be **moved** from one DC to another.

### 9.2 What is a GPO?
A **Group Policy Object** is a set of **settings** (security, system and desktop configuration, scripts, software…) that is **linked** to a site, the domain or an OU. It is applied **automatically** to the computers (Computer part) and users (User part) concerned, in the order **Local → Site → Domain → OU**. GPOs are used to **centralize and standardize** the configuration and security of every machine.

### 9.3 Security or distribution group? Which scopes?
- A **security** group is used to grant **permissions** on resources; it can also receive e-mail.
- A **distribution** group is an **e-mail distribution list** only: it grants **no permissions**.

| Scope | Possible members | Permissions on |
|---|---|---|
| **Domain local** | accounts and global or universal groups from the whole forest | resources of its own domain |
| **Global** | accounts and global groups from its own domain | resources of the whole forest |
| **Universal** | accounts and groups from the whole forest | resources of the whole forest (replicated in the global catalog) |

**AGDLP** best practice: **A**ccounts go into **G**lobal groups, which go into **D**omain **L**ocal groups, which receive the **P**ermissions.

## 10. Issues encountered

| Problem | Cause | Fix |
|---|---|---|
| VM does not boot (BdsDxe, PXE) | the Windows ISO was missing from the `isos` storage, only virtio-win was there | Windows Server 2025 ISO added and selected in the VM's CD drive |
| No disk during installation | no driver for the VirtIO SCSI controller | `vioscsi\2k25\amd64` driver loaded from the virtio-win CD |
| Installation stuck at 50 %, VM in **io-error** | the 40 GB disk had been created on `isos` (≈ 16 GB, already filled by the ISOs): storage full | disk deleted and recreated on `san-lvm` (9 % used out of 537 GB), then reinstall |
| Ctrl+Alt+Del caught by the local PC | the shortcut is intercepted by the host system | **Ctrl+Alt+Del** button in the noVNC side bar |
| No network adapter in Windows | missing virtio-net driver | virtio-win-guest-tools installed |
| Creating the `users` and `Computers` OUs rejected | names already used by the default containers | OUs named **Users27** and **Computers27** |
| Domain join: "domain controller could not be contacted" | the DC was on **169.254.x.x** (DHCP enabled, no gateway): installing the virtio drivers created a new network adapter, which lost the static IP | static IP 10.27.0.20 set again on the DC; the client then reaches the DC |
| Domain join: "specified username is invalid" | the `\` in `G27\Administrator` is badly sent by the AZERTY keyboard through noVNC | typed `Administrator` alone |
| The DC's NTP source stays `time.windows.com` | NTP GPO not yet picked up by the time service | to check: GPO linked to *Domain Controllers*, `gpresult /r`, then `w32tm /config /update` and a restart of `w32time` |

<img width="1919" height="837" alt="tp3-03-installation-io-error" src="https://github.com/user-attachments/assets/ba6486c4-0bfe-4b24-b268-9f90ef86218f" /> 

<img width="1908" height="710" alt="tp3-04-disque-sur-isos" src="https://github.com/user-attachments/assets/2d03223d-8075-48ba-9ada-9a694b114eed" />   

<img width="1914" height="839" alt="tp3-05-san-lvm-libre" src="https://github.com/user-attachments/assets/c077b2df-fedd-4c4d-af0d-de770b479f1a" /> 

<img width="1919" height="910" alt="tp3-11-jonction-echec" src="https://github.com/user-attachments/assets/d33632a1-ba9f-4b57-95bc-63250858bc11" /> 

<img width="1874" height="784" alt="tp3-13-ping-passerelle-client" src="https://github.com/user-attachments/assets/9375a3c3-175a-4ba4-90a4-f1d034420a1e" /> 

<img width="1590" height="743" alt="tp3-15-ipconfig-dc-apipa" src="https://github.com/user-attachments/assets/fab3efae-c59d-40d7-848a-527af0817f9c" /> 

<img width="1798" height="784" alt="tp3-16-ping-dc-ok" src="https://github.com/user-attachments/assets/c7a57fec-eb68-466b-89e1-a3930cb40030" /> 

<img width="1872" height="844" alt="tp3-17-nom-utilisateur-invalide" src="https://github.com/user-attachments/assets/19373fe1-3a70-48e4-9d90-adbb66af074d" /> 

