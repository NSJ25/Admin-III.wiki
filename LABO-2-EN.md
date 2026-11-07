# Network Administration — Lab 2: Clustering and SAN

*Version française : [Labo 2 - Cluster et SAN](Labo-2-Cluster-et-SAN)*

**Group 27** — Jérémie Nsenda, Oumou Fofana  
**Date:** November 7, 2026  
**Environment:** Proxmox VE 9.2, nested hypervisors running on EPHEC physical node **hyp-06**  

> The screenshots come from the Proxmox web interface set to French. The French menu name is given in brackets where it helps.

---

## 1. Objective

Join the group's two Proxmox hypervisors into a **cluster**, give them **shared storage** through an **iSCSI SAN**, and validate the setup by **live-migrating** a virtual machine from one hypervisor to the other without losing network connectivity.

## 2. Addressing plan

| Item | hyps2701 | hyps2702 |
|---|---|---|
| FQDN | hyps2701.lab.ephec-ti.be | hyps2702.lab.ephec-ti.be |
| Management (vmbr0, stuMgm) | 172.31.80.27/24 | 172.31.80.127/24 |
| SAN (bridge `san`, stuSan, MTU 9000) | 10.250.0.27/24 | 10.250.0.127/24 |
| Migration (bridge `migration`, stuMig) | 10.250.1.27/24 | 10.250.1.127/24 |
| VM network (bridge `vmnets`, stuVmNet) | no IP, VLAN aware | no IP, VLAN aware |

- Management gateway and DNS: 172.31.80.254
- VM network: VLAN 270, 10.27.0.0/24, pfSense gateway 10.27.0.254
- iSCSI portal: 10.250.0.206 (physical node hyp-06)
- Cluster name: `cluster-27`

## 3. Prerequisites

- Second Debian VM (`debian2-27`, VM 101) created on hyps2701: 5 GB VirtIO Block disk on the `vmdata` storage, bridge `vmnets`, VLAN tag 270.
- Second Proxmox node (hyps2702) installed, with its management IP on the interface connected to stuMgm.
- Enterprise repositories disabled and **no-subscription** repository added on both nodes (Updates → Repositories).

## 4. Network preparation

### 4.1 Interface mapping

The MAC addresses shown in the school's Proxmox interface were matched against the output of `ip -br link` on each hypervisor.

| Zone | hyps2701 | hyps2702 |
|---|---|---|
| stuMgm | nic0 — bc:24:11:04:54:b9 | nic0 — bc:24:11:bc:a0:c3 |
| stuVmNet | nic1 — bc:24:11:23:22:bb | nic1 — bc:24:11:2b:2a:34 |
| stuMig | nic2 — bc:24:11:64:fc:89 | nic2 — bc:24:11:e4:63:e3 |
| stuSan | nic3 — bc:24:11:71:84:76 | nic3 — bc:24:11:d7:0b:93 |  

<img width="1914" height="1080" alt="Capture d&#39;écran 2026-11-07 103909" src="https://github.com/user-attachments/assets/c3d83175-ce15-4827-a2b8-aa96addca8f6" />  
<img width="1922" height="1082" alt="Capture d&#39;écran 2026-11-07 103925" src="https://github.com/user-attachments/assets/46bac380-dd99-4055-8244-030ac54cfb73" />  
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 103559" src="https://github.com/user-attachments/assets/61c06c86-28da-4f1d-b280-6b7d5bee6e69" />  
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 103639" src="https://github.com/user-attachments/assets/7b0fb00c-f2b9-4b26-be1b-3a0bc9ddbb34" />  

### 4.2 Bridge creation

On each node (System → Network → Create → Linux Bridge):

- `san`: SAN network IP, port `nic3`, **MTU 9000** (jumbo frames, which reduce the number of frames needed to carry iSCSI blocks);
- `migration`: migration network IP, port `nic2`;
- `vmnets`: no IP, VLAN aware, port `nic1`. It already existed on hyps2701 from Lab 1 and was created with **the same name** on hyps2702, which is required for migration.  

<img width="1914" height="1080" alt="Capture d&#39;écran 2026-11-07 105054" src="https://github.com/user-attachments/assets/54c48a42-ceb6-47e3-b17a-404329bf1be1" />  
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 105906" src="https://github.com/user-attachments/assets/5583f174-c512-48e5-b794-8d9e359c5658" />  
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 105955" src="https://github.com/user-attachments/assets/ac414d22-4955-477f-ba78-b107d9e57c8c" />  
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 110105" src="https://github.com/user-attachments/assets/2271b867-b266-4fb3-b29d-ccd0999edaeb" />  


### 4.3 Verification

From hyps2701, both networks answer. An 8972-byte ping with fragmentation disabled (`-M do`) confirms the 9000-byte MTU end to end.

<img width="1257" height="580" alt="Capture d&#39;écran 2026-11-07 110813" src="https://github.com/user-attachments/assets/c1eb6f94-659d-4508-a5cf-39016edc0bdf" />
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 103559" src="https://github.com/user-attachments/assets/e05c33df-37e7-460b-8a90-085510193ae3" />

## 5. Cluster creation

1. On **hyps2701** (the node already hosting the VMs): Datacenter → Cluster (*Grappe de serveurs*) → **Create Cluster**, name `cluster-27`, Link 0 = **10.250.1.27** (migration network).
2. Copy the **Join Information**.
3. On **hyps2702** (empty node): **Join Cluster**, using the root password of hyps2701, with Link 0 = **10.250.1.127**.  

<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 112151" src="https://github.com/user-attachments/assets/414cee0c-751c-4f5c-b259-ceeff4a42c98" />  
<img width="1919" height="1077" alt="Capture d&#39;écran 2026-11-07 112200" src="https://github.com/user-attachments/assets/3c2fb110-3b39-4167-82e1-9ca824869939" />  
<img width="1919" height="1079" alt="Capture d&#39;écran 2026-11-07 112449" src="https://github.com/user-attachments/assets/2726f425-97bb-4557-9ebe-e836dd4d2d77" />  
<img width="1919" height="1079" alt="Capture d&#39;écran 2026-11-07 112932" src="https://github.com/user-attachments/assets/f675ba75-f5b0-425b-a5b4-d72ba7cbcb0e" /> 
<img width="1919" height="1080" alt="Capture d&#39;écran 2026-11-07 110105" src="https://github.com/user-attachments/assets/8fd76e8d-2de2-4c19-a42e-cbef46112cb7" />  


Both nodes appear under "Datacenter (cluster-27)". Migrations were then forced onto the dedicated network: Datacenter → Options → Migration Settings → type `secure`, network `10.250.1.0/24`.

<img width="1919" height="837" alt="Capture d&#39;écran 2026-11-07 113315" src="https://github.com/user-attachments/assets/b19e6bda-2ef2-4945-953c-741c812cc01d" />


## 6. SAN configuration

### 6.1 iSCSI storage

Datacenter → Storage → Add → iSCSI:

- ID: `iscsi-27`
- Portal: `10.250.0.206`
- Target: the group 27 target
- Nodes: all
- Use LUNs directly: disabled (an LVM is placed on top)


<img width="1919" height="882" alt="Capture d&#39;écran 2026-11-07 115355" src="https://github.com/user-attachments/assets/ee8d54f9-4a51-4f5e-9641-115787e9190a" />  
<img width="1919" height="988" alt="Capture d&#39;écran 2026-11-07 113831" src="https://github.com/user-attachments/assets/ab7046eb-1e75-4bc2-a3d9-54c45c52a5c2" />  

### 6.2 Shared LVM

Datacenter → Storage → Add → LVM:

- ID: `san-lvm`
- Base storage: `iscsi-27`
- **Shared** option checked
- Nodes: all

The "Shared" option tells Proxmox that both nodes access the same volume, so a disk does not need to be copied during a migration.

`iscsi-27` and `san-lvm` are visible on both nodes. The local `vmdata` storage (ZFS) was restricted to hyps2701 only.

<img width="469" height="602" alt="Capture d&#39;écran 2026-11-07 115446" src="https://github.com/user-attachments/assets/1da07fc1-fc0c-4922-87a8-6a1db9cc7ec6" />


## 7. Validation: live migration

1. Removed the ISO from the VM's CD/DVD drive: the ISO is stored on hyps2701's `local` storage, which hyps2702 cannot see.
2. Connectivity test **before** migration: `debian2-27` reaches `debian27` (10.27.0.10).
3. Migrated `debian2-27` (VM 101) to **hyps2702**, target storage **san-lvm**, **online** mode.
4. Connectivity test **after** migration.  

 
<img width="780" height="447" alt="Capture d&#39;écran 2026-11-07 115625" src="https://github.com/user-attachments/assets/c3ecde55-2314-4d2a-866b-99923c94317c" />  
<img width="1804" height="909" alt="Capture d&#39;écran 2026-11-07 115921" src="https://github.com/user-attachments/assets/74ce7e03-0b6a-48b3-b3ab-745ebd381a5c" />  
<img width="1882" height="817" alt="Capture d&#39;écran 2026-11-07 120037" src="https://github.com/user-attachments/assets/11496e55-d325-4661-9759-37234264fd76" />


The task log confirms that migration traffic uses the dedicated network ("use dedicated network address for sending migration traffic (10.250.1.127)") and that the disk is moved from `vmdata` to `san-lvm`.

<img width="1843" height="727" alt="Capture d&#39;écran 2026-11-07 120049" src="https://github.com/user-attachments/assets/9f45d1de-25a0-40b6-b2af-d9df6e73c616" />
<img width="454" height="572" alt="Capture d&#39;écran 2026-11-07 120403" src="https://github.com/user-attachments/assets/1c627478-370f-4e3e-b2c3-675af4961aa9" />
<img width="723" height="220" alt="Capture d&#39;écran 2026-11-07 120510" src="https://github.com/user-attachments/assets/f72c49d8-000d-4995-9114-184b253355ff" />


**Result:** VM 101 runs on hyps2702, and the two VMs, now on two different hypervisors, can still communicate. Traffic goes through VLAN 270 on the stuVmNet network. The lab is validated.

## 8. Issues encountered

| Issue | Cause | Fix |
|---|---|---|
| Creating the 2nd VM: `ZFS error … out of space` | the mirrored ZFS pool was full, because each VM disk reserved its full size | enabled thin provisioning on `vmdata` and used a 5 GB disk |
| `san` bridge creation rejected (MTU) | the physical interface `nic3` was still at MTU 1500 | set `nic3` to MTU 9000 before creating the bridge |
| First san and migration pings unanswered | network configuration not yet applied on one node | "Apply Configuration" on both nodes |
| iSCSI: `unable to resolve portal address` | typo in the portal address (10.250.0.296) | corrected to 10.250.0.206 |

## 9. Notes

- With **only two nodes**, losing one node means losing quorum (1 vote out of 2): the remaining node then blocks some operations. In production, a cluster would use three nodes or an external arbiter (QDevice).
- The first migration is slow, because the disk is copied from local storage to the SAN. Once the disk is on `san-lvm`, a later migration only transfers memory.

