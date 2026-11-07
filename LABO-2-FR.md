# Administration des réseaux — Labo 2 : Clustering et SAN

*English version: [Lab 2 - Clustering and SAN](Lab-2-Clustering-and-SAN)*

**Groupe 27** — Jérémie Nsenda, Oumou Fofana
**Date :** 7 novembre 2026
**Environnement :** Proxmox VE 9.2, hyperviseurs imbriqués sur le nœud physique **hyp-06** de l'EPHEC

---

## 1. Objectif

Réunir les deux hyperviseurs Proxmox du groupe dans une **grappe de serveurs (cluster)**, leur donner un **stockage partagé** via un **SAN iSCSI**, puis valider l'ensemble en **migrant à chaud** une machine virtuelle d'un hyperviseur à l'autre, sans perte de connectivité réseau.

## 2. Plan d'adressage

| Élément | hyps2701 | hyps2702 |
|---|---|---|
| FQDN | hyps2701.lab.ephec-ti.be | hyps2702.lab.ephec-ti.be |
| Management (vmbr0, stuMgm) | 172.31.80.27/24 | 172.31.80.127/24 |
| SAN (bridge `san`, stuSan, MTU 9000) | 10.250.0.27/24 | 10.250.0.127/24 |
| Migration (bridge `migration`, stuMig) | 10.250.1.27/24 | 10.250.1.127/24 |
| Réseau des VM (bridge `vmnets`, stuVmNet) | sans IP, VLAN aware | sans IP, VLAN aware |

- Passerelle et DNS du management : 172.31.80.254
- Réseau des VM : VLAN 270, 10.27.0.0/24, passerelle pfSense 10.27.0.254
- Portail iSCSI : 10.250.0.206 (nœud physique hyp-06)
- Nom de la grappe : `cluster-27`

## 3. Prérequis

- Deuxième VM Debian (`debian2-27`, VM 101) créée sur hyps2701 : VirtIO Block 5 Go sur le stockage `vmdata`, bridge `vmnets`, tag VLAN 270.
- Deuxième Proxmox (hyps2702) installé avec l'IP de management sur l'interface reliée à stuMgm.
- Dépôts *enterprise* désactivés et dépôt **no-subscription** ajouté sur les deux nœuds (Mises à jour → Dépôts).

## 4. Préparation du réseau

### 4.1 Correspondance des interfaces

Les MAC relevées dans l'interface Proxmox de l'école ont été comparées à la sortie de `ip -br link` sur chaque hyperviseur.

| Zone | hyps2701 | hyps2702 |
|---|---|---|
| stuMgm | nic0 — bc:24:11:04:54:b9 | nic0 — bc:24:11:bc:a0:c3 |
| stuVmNet | nic1 — bc:24:11:23:22:bb | nic1 — bc:24:11:2b:2a:34 |
| stuMig | nic2 — bc:24:11:64:fc:89 | nic2 — bc:24:11:e4:63:e3 |
| stuSan | nic3 — bc:24:11:71:84:76 | nic3 — bc:24:11:d7:0b:93 |

![Cartes réseau de hyp2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-01-hyp2701-cartes-reseau.png)

![Cartes réseau de hyp2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-02-hyp2702-cartes-reseau.png)

![ip -br link sur hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-03-hyps2701-ip-link.png)

![ip -br link sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-04-hyps2702-ip-link.png)

### 4.2 Création des bridges

Sur chaque nœud (Système → Réseau → Créer → Linux Bridge) :

- `san` : IP du réseau SAN, port `nic3`, **MTU 9000** (jumbo frames, pour réduire le nombre de trames lors des transferts de blocs iSCSI) ;
- `migration` : IP du réseau de migration, port `nic2` ;
- `vmnets` : sans IP, VLAN aware, port `nic1`. Il existait déjà sur hyps2701 depuis le labo 1 et a été créé avec **le même nom** sur hyps2702, condition nécessaire à la migration.

![Bridge san sur hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-05-bridge-san-hyps2701.png)

![Bridge san sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-06-bridge-san-hyps2702.png)

![Bridge migration sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-07-bridge-migration-hyps2702.png)

### 4.3 Vérification

Depuis hyps2701, les deux réseaux répondent, et un ping de 8972 octets avec interdiction de fragmentation (`-M do`) confirme le MTU de 9000 de bout en bout.

![Pings san et migration](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-08-ping-san-migration.png)

![Test du MTU 9000](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-09-ping-mtu-9000.png)

## 5. Création de la grappe

1. Sur **hyps2701** (le nœud qui héberge déjà les VM) : Centre de données → Grappe de serveurs → **Créer une grappe**, nom `cluster-27`, Lien 0 = **10.250.1.27** (réseau de migration).
2. Copie de l'**information de jonction**.
3. Sur **hyps2702** (nœud vide) : **Joindre la grappe**, avec le mot de passe root de hyps2701 et Lien 0 = **10.250.1.127**.

![Création de la grappe](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-10-creation-grappe.png)

![Information de jonction](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-11-information-jonction.png)

![Jonction depuis hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-12-jonction-hyps2702.png)

![Tâche de jonction](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-13-jonction-tache.png)

Les deux nœuds apparaissent sous « Centre de données (cluster-27) ». Les migrations ont ensuite été forcées sur le réseau dédié : Centre de données → Options → Paramètres de migration → type `secure`, réseau `10.250.1.0/24`.

![Grappe avec les deux nœuds](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-14-grappe-deux-noeuds.png)

## 6. Configuration du SAN

### 6.1 Stockage iSCSI

Centre de données → Stockage → Ajouter → iSCSI :

- ID : `iscsi-27`
- Portail : `10.250.0.206`
- Cible : la cible correspondant au groupe 27
- Nœuds : tous
- Utilisation directe des LUN : désactivée (un LVM est posé par-dessus)

![Ping du portail iSCSI](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-15-ping-portail-iscsi.png)

![Cibles iSCSI découvertes](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-16-cibles-iscsi.png)

### 6.2 LVM partagé

Centre de données → Stockage → Ajouter → LVM :

- ID : `san-lvm`
- Stockage de base : `iscsi-27`
- Option **Partagé** cochée
- Nœuds : tous

L'option « Partagé » indique à Proxmox que les deux nœuds accèdent au même volume : lors d'une migration, le disque n'a donc pas besoin d'être recopié.

`iscsi-27` et `san-lvm` sont visibles sur les deux nœuds. Le stockage local `vmdata` (ZFS) a été restreint au seul nœud hyps2701.

![Stockages visibles sur les deux nœuds](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-17-stockages-partages.png)

## 7. Validation : migration à chaud

1. Retrait de l'ISO du lecteur CD/DVD de la VM : l'ISO se trouve sur le stockage `local` de hyps2701, que hyps2702 ne voit pas.
2. Test de connectivité **avant** migration : `debian2-27` joint `debian27` (10.27.0.10).
3. Migration de `debian2-27` (VM 101) vers **hyps2702**, stockage cible **san-lvm**, mode **en ligne**.
4. Test de connectivité **après** migration.

![Retrait de l'ISO](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-18-retrait-iso.png)

![Ping avant migration](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-19-ping-avant-migration.png)

![Paramètres de migration](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-20-migration-parametres.png)

Le journal confirme que le trafic de migration passe par le réseau dédié (« use dedicated network address for sending migration traffic (10.250.1.127) ») et que le disque est déplacé de `vmdata` vers `san-lvm`.

![Journal de migration](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-21-migration-journal.png)

![VM 101 sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-22-vm-sur-hyps2702.png)

![Ping après migration](https://github.com/NSJ25/Admin-III/raw/main/images/tp2-23-ping-apres-migration.png)

**Résultat :** la VM 101 tourne sur hyps2702, et les deux VM, désormais sur deux hyperviseurs différents, communiquent toujours. Le trafic passe par le VLAN 270 sur le réseau stuVmNet. Le labo est validé.

## 8. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Création de la 2e VM : `ZFS error … out of space` | le pool ZFS en miroir était plein, chaque disque de VM réservant toute sa taille | activation de l'allocation granulaire (thin provisioning) sur `vmdata`, disque de 5 Go |
| Création du bridge `san` refusée (MTU) | l'interface physique `nic3` était restée à 1500 | passage de `nic3` à MTU 9000 avant le bridge |
| Premiers pings san et migration sans réponse | configuration réseau pas encore appliquée sur un nœud | « Appliquer la configuration » sur les deux nœuds |
| Ajout iSCSI : `unable to resolve portal address` | faute de frappe dans le portail (10.250.0.296) | correction en 10.250.0.206 |

## 9. Remarques

- Avec **deux nœuds seulement**, la perte d'un nœud fait perdre le quorum (1 vote sur 2) : le nœud restant bloque alors certaines opérations. En production, on utiliserait trois nœuds ou un arbitre externe (QDevice).
- La première migration est lente, car le disque est copié du stockage local vers le SAN. Une fois le disque sur `san-lvm`, une migration suivante ne transfère plus que la mémoire.
