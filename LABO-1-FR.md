# Labo 1 : installation et découverte de l'hyperviseur Proxmox

| | |
|---|---|
| **Cours** | Administration réseau, travaux pratiques (EPHEC, 3TI) |
| **Groupe** | 27 |
| **Auteurs** | Jérémie Nsenda, Oumou Fofana |
| **Date de rédaction** | 10 octobre 2026 |
| **Version** | 1.0 |

> **Objectif du document :** décrire, étape par étape, la mise en place de l'infrastructure du groupe 27 : un pare-feu pfSense, un hyperviseur Proxmox VE et une première machine virtuelle Debian. Chaque étape explique **ce qu'on fait**, **pourquoi on le fait** et **comment vérifier** que cela fonctionne. Les erreurs rencontrées et leurs solutions sont regroupées à la section 7.

---

## Table des matières

1. [Introduction](#1-introduction)
2. [Infrastructure et plan d'adressage](#2-infrastructure-et-plan-dadressage)
3. [Accès à l'infrastructure](#3-accès-à-linfrastructure)
4. [Pare-feu pfSense](#4-pare-feu-pfsense)
5. [Hyperviseur Proxmox VE](#5-hyperviseur-proxmox-ve)
6. [Déploiement de la VM Debian](#6-déploiement-de-la-vm-debian)
7. [Problèmes rencontrés et solutions](#7-problèmes-rencontrés-et-solutions)
8. [État d'avancement et conclusion](#8-état-davancement-et-conclusion)
9. [Bibliographie](#9-bibliographie)

---

## 1. Introduction

**Proxmox VE** est un hyperviseur de type 1 (*bare metal*) : il s'installe directement sur la machine et permet de faire tourner des machines virtuelles (VM). Il repose sur **KVM** et sur une base **Debian**, avec une interface web de gestion [2]. On peut donc aussi l'administrer en ligne de commande avec les commandes Debian habituelles et les outils propres à Proxmox (`pvesh`, `pvesm`, `qm`) [2][3].

Dans ce premier labo [1], nous mettons en place :

- un **pare-feu pfSense**, qui joue le rôle de routeur entre nos réseaux et Internet [5] ;
- un premier **hyperviseur Proxmox** ;
- un **réseau isolé pour nos VM**, grâce à un VLAN ;
- une **VM Debian** qui doit avoir accès à Internet. C'est le critère de réussite du labo.

Notre pare-feu et nos hyperviseurs sont eux-mêmes des VM, hébergées sur l'infrastructure Proxmox commune de l'EPHEC (`hyp-01.lab.ephec-ti.be`). Nous les appellerons les « hyperviseurs physiques ».

---

## 2. Infrastructure et plan d'adressage

### 2.1 Schéma réseau

![Figure 1 : schéma réseau de l'infrastructure du groupe 27](fig01-schema-reseau.png)

*Figure 1 : schéma réseau de l'infrastructure du groupe 27 (réalisé par nos soins à partir de l'énoncé [1]).*

Comme le montre la **figure 1**, trois zones de couche 2 sont utilisées dans ce labo :

| Zone L2 | Rôle | Sous-réseau |
|---|---|---|
| **stuWan** | Accès Internet du pare-feu | 172.31.90.0/24 |
| **stuMgm** | Réseau de gestion : administration du pare-feu et de l'hyperviseur depuis le serveur de rebond | 172.31.80.0/24 |
| **stuVmNet** | Réseau des VM, partagé par tous les groupes. Notre trafic y est isolé dans le **VLAN 270** | 10.27.0.0/24 |

Les zones **stuMig** et **stuSAN** serviront au labo suivant (cluster de deux hyperviseurs).

### 2.2 Règle de calcul des adresses

L'énoncé [1] écrit les adresses avec **GID** (*Group ID*). Pour nous, GID = **27** :

| Notation de l'énoncé | Signification | Groupe 27 |
|---|---|---|
| `GID` | le numéro du groupe | 27 |
| `2GID` | un « 2 » placé devant le numéro | 227 |
| `GID0` | le numéro suivi d'un « 0 » | 270 |

### 2.3 Plan d'adressage

| Équipement / interface | Adresse | Passerelle / DNS | Source dans l'énoncé [1] |
|---|---|---|---|
| pfSense, WAN (vtnet0) | 172.31.90.27/24 | 172.31.90.254 | p. 4-5 |
| pfSense, MGM (vtnet1) | 172.31.80.227/24 | - | p. 6 |
| pfSense, VLAN 270 sur vtnet2 (OPT2) | 10.27.0.254/24 | - (c'est la passerelle des VM) | p. 8 et 15 |
| Plage DHCP des VM | 10.27.0.100 à 10.27.0.200 | 10.27.0.254 | notre choix |
| Proxmox hyps2701 (vmbr0) | 172.31.80.27/24 | 172.31.80.254 | p. 12 |
| FQDN de l'hyperviseur | hyps2701.lab.ephec-ti.be | - | p. 12 |
| IP de test temporaire (vmnets.270) | 10.27.0.253/24 | - | p. 15 |
| ID de VLAN des VM | 270 | - | p. 6 |

### 2.4 Inventaire des cartes réseau

| VM | Carte | Adresse MAC | Bridge | Nom dans l'OS invité |
|---|---|---|---|---|
| fwns2701 (pfSense) | net0 | BC:24:11:AF:EF:01 | stuWan | vtnet0 → **WAN** |
| fwns2701 | net1 | BC:24:11:45:F5:81 | stuMgm | vtnet1 → **LAN/MGM** |
| fwns2701 | net2 | BC:24:11:10:5B:79 | stuVmNet | vtnet2 → **OPT1/VMNet** |
| hyps2701 (Proxmox) | net0 | BC:24:11:04:54:B9 | stuMgm | ens18 → **vmbr0** |
| hyps2701 | net1 | BC:24:11:23:22:BB | stuVmNet | ens19 → **vmnets** |
| hyps2701 | net2 | BC:24:11:64:FC:89 | stuMig | (labo suivant) |
| hyps2701 | net3 | BC:24:11:71:84:76 | stuSan (MTU 9000) | (labo suivant) |

> **Pourquoi noter les MAC ?** Pendant l'installation, pfSense et Proxmox affichent les cartes sous des noms génériques (vtnet0, ens18…). Seule l'adresse MAC permet de savoir avec certitude quelle carte est branchée sur quel réseau. C'est la principale source d'erreur de ce labo.

---

## 3. Accès à l'infrastructure

Deux accès sont utilisés :

1. **L'interface Proxmox commune**, `https://hyp-01.lab.ephec-ti.be`, avec le compte de groupe `stu27`. Elle donne accès à nos trois VM (4271 hyps2701, 4272 hyps2702 et 4273 fwns2701) et à leur **console**, c'est-à-dire leur « écran ».
2. **Le serveur de rebond** (*jump server*), une machine placée dans le réseau de gestion stuMgm, d'où l'on peut joindre les interfaces de gestion de notre pare-feu et de notre hyperviseur. On s'y connecte en RDP sur `193.190.65.82`, via le VDI de l'EPHEC.

> ⚠️ D'après l'énoncé, les groupes 26 à 30 utilisent le port **33896**. Ce port ne répondait pas. Nous avons donc utilisé le port **33893**, qui mène au serveur de rebond `jmps0003` (voir la section 7).

---

## 4. Pare-feu pfSense

Le pare-feu **fwns2701** route le trafic entre nos réseaux et Internet. Pour l'instant, il sert uniquement de routeur. Il sera durci lors des labos de sécurité.

### 4.1 Préparation : identification des cartes réseau

Dans `hyp-01` → VM **4273 (fwns2701)** → onglet **Matériel**, nous avons relevé l'adresse MAC et le bridge de chaque carte réseau (**figure 2**).

![Figure 2 : matériel de la VM fwns2701](fig02-fwns2701-materiel.png)

*Figure 2 : configuration matérielle de la VM fwns2701. net0 est sur stuWan, net1 sur stuMgm et net2 sur stuVmNet.*

### 4.2 Installation de pfSense

1. Démarrer la VM fwns2701, puis ouvrir l'onglet **Console**.
2. Dans l'installateur, choisir comme **WAN** la carte de MAC `bc:24:11:af:ef:01` (vtnet0) et la configurer en statique : `172.31.90.27/24`, passerelle et DNS `172.31.90.254`. L'installateur a besoin d'Internet pour télécharger pfSense.
3. Aucune interface LAN n'est nécessaire pendant l'installation. Choisir **Install pfSense CE**, garder les options par défaut, puis laisser la machine redémarrer.

> 📷 **Capture à ajouter :** l'écran de configuration du WAN dans l'installateur.

### 4.3 Affectation des interfaces (console)

Après le redémarrage, on utilise l'option **1) Assign Interfaces** du menu console :

- VLAN maintenant ? → `n` (le VLAN sera créé plus tard depuis l'interface web) ;
- WAN → `vtnet0`, LAN → `vtnet1`, Optional 1 → `vtnet2`.

![Figure 3 : affectation des interfaces dans la console pfSense](fig03-pfsense-assign-interfaces.png)

*Figure 3 : affectation des interfaces. WAN → vtnet0, LAN → vtnet1, OPT1 → vtnet2.*

La **figure 3** montre le récapitulatif avant validation. On compare chaque nom avec la MAC relevée à la figure 2.

### 4.4 Adressage IP (console)

On utilise l'option **2) Set interface(s) IP address** pour chaque interface :

| Question | WAN | LAN (gestion) |
|---|---|---|
| Adresse IPv4 | `172.31.90.27/24` | `172.31.80.227/24` |
| Passerelle | `172.31.90.254`, et oui pour la passerelle par défaut | aucune (Entrée) |
| IPv6 | non | non |
| Serveur DHCP | **non** | **non** |
| Revenir en HTTP | non | non |

> **Pourquoi pas de DHCP ici ?** L'énoncé l'interdit explicitement (« DO NOT ENABLE DHCP ANYWHERE », p. 5). Les réseaux stuWan et stuMgm sont **partagés** entre tous les groupes : un serveur DHCP à cet endroit distribuerait des adresses aux machines des autres groupes et perturberait tout le labo.

![Figure 4 : configuration IP du WAN](fig04-pfsense-ip-wan.png)

*Figure 4 : configuration du WAN en 172.31.90.27/24, passerelle 172.31.90.254, sans DHCP.*

![Figure 5 : menu console de pfSense après configuration](fig05-pfsense-menu-console.png)

*Figure 5 : état final dans la console. WAN en 172.31.90.27/24, LAN en 172.31.80.227/24, OPT1 sur vtnet2 (sans IP).*

La **figure 5** confirme que les adresses sont bien appliquées. L'option **3) Reset admin account and password**, visible dans ce menu, nous a servi à la section 7.

### 4.5 Accès à l'interface web et premier test

Depuis le serveur de rebond, on vérifie d'abord que le pare-feu répond sur le réseau de gestion (**figure 6**) :

```bash
ping 172.31.80.227
```

![Figure 6 : ping du serveur de rebond vers pfSense](fig06-ping-rebond-pfsense.png)

*Figure 6 : le serveur de rebond (jmps0003) joint l'interface de gestion de pfSense, avec 0 % de perte.*

On ouvre ensuite `https://172.31.80.227` dans le navigateur du serveur de rebond, on accepte l'avertissement de certificat (auto-signé), puis on se connecte avec le compte `admin`.

### 4.6 Renommage des interfaces

Dans pfSense, l'interface appelée « LAN » est en réalité notre interface de **gestion**. Pour éviter toute confusion [1] :

- **Interfaces → LAN** : Description `MGM`, puis **Save** et **Apply Changes** ;
- **Interfaces → OPT1** : cocher **Enable**, Description `VMNet`, IPv4 Configuration Type `None`, puis **Save** et **Apply Changes**.

### 4.7 Création du VLAN 270 et de l'interface des VM

**Pourquoi un VLAN ?** La zone stuVmNet est partagée par tous les groupes. Le VLAN 270 crée un réseau logique qui n'appartient qu'à nous : nos VM ne voient pas le trafic des autres groupes, et inversement [6].

1. **Interfaces → Assignments → VLANs → + Add** : Parent interface `vtnet2`, VLAN Tag `270`, Description `VLAN270-VMs`, puis **Save**.
2. **Interfaces → Assignments**, ligne *Available network ports* : choisir `VLAN 270 on vtnet2`, puis **+ Add**. L'interface **OPT2** est créée (**figure 7**).
3. Cliquer sur **OPT2** : cocher **Enable**, IPv4 Configuration Type `Static IPv4`, adresse `10.27.0.254` / `24`, Upstream gateway `None`, puis **Save** et **Apply Changes** (**figure 8**).

![Figure 7 : affectation finale des interfaces](fig07-pfsense-assignments.png)

*Figure 7 : affectation finale. WAN (vtnet0), MGM (vtnet1), VMNet (vtnet2) et OPT2 (VLAN 270 sur vtnet2).*

![Figure 8 : adresse IP de l'interface OPT2](fig08-pfsense-opt2-ip.png)

*Figure 8 : configuration IPv4 statique de l'interface OPT2 (VLAN 270), adresse 10.27.0.254/24, sans passerelle amont.*

L'adresse `10.27.0.254` sera la **passerelle par défaut** de nos VM. On laisse « Upstream gateway » sur `None`, car OPT2 est un réseau interne et non une sortie vers Internet.

### 4.8 Règle de pare-feu

Par défaut, pfSense **bloque** tout trafic entrant sur une nouvelle interface. Sans règle, nos VM n'auraient aucun accès. Dans **Firewall → Rules → OPT2 → Add** :

| Champ | Valeur |
|---|---|
| Action | Pass |
| Address Family | IPv4 |
| Protocol | **Any** |
| Source / Destination | Any / Any |
| Description | allow any |

![Figure 9 : règle de pare-feu sur OPT2](fig09-pfsense-regle-opt2.png)

*Figure 9 : règle « allow any » sur l'interface OPT2, appliquée avec succès.*

> **Attention au champ Protocol :** il doit valoir **Any**. Avec `TCP` seulement, les requêtes DNS (UDP) et les pings (ICMP) des VM seraient bloqués, et la VM Debian n'aurait pas Internet.

### 4.9 Serveur DHCP pour les VM

**Services → DHCP Server → OPT2** : cocher **Enable**, plage `10.27.0.100` à `10.27.0.200`, laisser DNS et Gateway vides (pfSense donne alors son adresse 10.27.0.254), puis **Save**.

Ici, contrairement à la section 4.4, le DHCP est **voulu** : le VLAN 270 n'appartient qu'à nous, donc il ne gêne aucun autre groupe.

> 📷 **Capture à ajouter :** la page Services → DHCP Server → OPT2.

### 4.10 Validation de pfSense

| Test | Commande / menu | Résultat attendu | Statut |
|---|---|---|---|
| Gestion joignable | `ping 172.31.80.227` depuis le serveur de rebond | réponses | ✅ (figure 6) |
| pfSense a Internet | **Diagnostics → Ping** → `www.google.com` | réponses | 📷 capture à ajouter |
| VLAN fonctionnel | voir la section 5.7 | - | - |

---

## 5. Hyperviseur Proxmox VE

### 5.1 Préparation

Dans `hyp-01` → VM **4271 (hyps2701)** → **Matériel** (**figure 10**) :

- **virtio0 (8 Go)** : disque système de Proxmox ;
- **virtio1 et virtio2 (16 Go chacun)** : les deux disques du futur volume ZFS ;
- **net0** (stuMgm) pour la gestion et **net1** (stuVmNet) pour le réseau des VM.

![Figure 10 : matériel de la VM hyps2701](fig10-hyps2701-materiel.png)

*Figure 10 : configuration matérielle de hyps2701. Trois disques (8, 16 et 16 Go) et quatre cartes réseau.*

### 5.2 Installation de Proxmox VE

1. Démarrer hyps2701, puis ouvrir la **Console** et choisir **Install Proxmox VE (Graphical)**.
2. **Disque cible** : le disque de **8 Go** (virtio0). Les deux disques de 16 Go sont gardés pour le ZFS.
3. Pays `Belgium`, fuseau `Europe/Brussels`, clavier `Belgian`, puis le mot de passe root.
4. **Réseau de gestion** : la carte de MAC `BC:24:11:04:54:B9` (stuMgm), le FQDN `hyps2701.lab.ephec-ti.be`, l'adresse `172.31.80.27/24`, et la passerelle et le DNS `172.31.80.254`.
5. On peut ignorer l'avertissement d'espace disque faible, comme l'indique l'énoncé [1].

> 📷 **Capture à ajouter :** l'écran « Management Network Configuration » de l'installateur.

### 5.3 Administration : interface web ou ligne de commande

L'interface web de Proxmox est normalement disponible sur `https://172.31.80.27:8006` [2]. Depuis le serveur de rebond utilisé (jmps0003), le **ping** vers 172.31.80.27 fonctionne, mais le **port 8006** reste inaccessible (« The connection has timed out »).

Nous avons donc réalisé la configuration **en ligne de commande**, dans la console de hyps2701 (`hyp-01` → VM 4271 → Console, connexion en `root`). L'interface web ne fait qu'appeler la même API que la commande `pvesh` [3] : le résultat est donc identique.

### 5.4 Bridge « vmnets » pour le réseau des VM

Un **Linux bridge** est un switch virtuel : brancher la carte d'une VM sur un bridge revient à brancher un câble dans un switch [4]. Le bridge `vmnets` doit être :

- **sans adresse IP**, car l'hyperviseur n'a rien à faire sur ce réseau ;
- **VLAN-aware**, pour transporter le VLAN 270 ;
- **relié à la carte physique stuVmNet** (ens19), pour sortir de l'hyperviseur et rejoindre pfSense.

```bash
ip -br link                                    # liste les cartes et leurs MAC : ens19 = BC:24:11:23:22:BB (stuVmNet)
pvesh create /nodes/hyps2701/network --iface vmnets --type bridge \
      --bridge_ports ens19 --bridge_vlan_aware 1  # crée le bridge
pvesh set /nodes/hyps2701/network              # applique la configuration réseau
ip -br link show vmnets                        # vérification : vmnets doit être UP
```

Équivalent dans l'interface web : *Système → Réseau → Créer → Linux Bridge*, puis **Appliquer la configuration**.

> 📷 **Capture à ajouter :** la sortie de `ip -br link` et de `cat /etc/network/interfaces`.

### 5.5 Volume ZFS en miroir pour les disques des VM

Le **RAID 1 (miroir)** écrit les mêmes données sur les deux disques : si l'un tombe en panne, les VM restent disponibles [7].

```bash
lsblk                                              # repère les disques : vda (8G, système), vdb et vdc (16G, vides)
zpool create -f vmdata mirror /dev/vdb /dev/vdc    # crée le pool ZFS en miroir
pvesm add zfspool vmdata --pool vmdata --content images,rootdir   # le déclare comme stockage Proxmox
zpool status vmdata                                # vérification : mirror-0, disques ONLINE
pvesm status                                       # vérification : vmdata « active »
```

Équivalent dans l'interface web : *Disques → ZFS → Créer : ZFS*, avec le niveau RAID *Mirror*.

> 📷 **Capture à ajouter :** la sortie de `zpool status vmdata`.

### 5.6 Image ISO de Debian

Le stockage `local` range les ISO dans `/var/lib/vz/template/iso`. On choisit la version **netinst** de Debian, plus légère, car l'espace disque est limité [8] :

```bash
cd /var/lib/vz/template/iso
wget https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso
ls -lh
```

### 5.7 Validation du VLAN depuis l'hyperviseur

On branche **temporairement** l'hyperviseur sur le VLAN 270 pour vérifier qu'il joint pfSense. Ces commandes ne sont pas enregistrées dans la configuration : elles disparaissent au redémarrage.

```bash
bridge vlan add dev vmnets vid 270 self                      # autorise le VLAN 270 sur le bridge
ip link add link vmnets name vmnets.270 type vlan id 270     # crée l'interface VLAN (vmnets.GID0)
ip addr add 10.27.0.253/24 dev vmnets.270                    # IP de test
ip link set vmnets.270 up
ping -c 4 10.27.0.254                                        # doit répondre : pfSense via le VLAN 270
ip link del vmnets.270                                       # retire l'IP de test après validation
```

> **Pourquoi retirer l'IP ?** Une IP sur une interface rend l'hyperviseur joignable depuis ce réseau, ce qui l'expose inutilement. La bonne pratique est de ne pas mettre d'IP sur les réseaux non techniques [1].

> 📷 **Capture à ajouter :** le résultat du `ping -c 4 10.27.0.254`.

---

## 6. Déploiement de la VM Debian

Création de la VM avec les paramètres de l'énoncé [1], en une seule commande [3] :

```bash
qm create 100 --name debian27 --memory 1024 --cores 1 --ostype l26 \
   --virtio0 vmdata:8 \
   --net0 virtio,bridge=vmnets,tag=270,firewall=0 \
   --cdrom local:iso/debian-13.1.0-amd64-netinst.iso \
   --boot order='virtio0;ide2'
qm config 100        # vérifie la configuration
```

| Option | Rôle | Consigne de l'énoncé |
|---|---|---|
| `--virtio0 vmdata:8` | disque de 8 Go, VirtIO Block, sur le pool ZFS | « 8 Go, VirtIO Block » |
| `--net0 …bridge=vmnets,tag=270` | carte réseau dans le VLAN 270 | « même tag VLAN que le pare-feu » |
| `firewall=0` | pare-feu Proxmox désactivé sur la carte | « désactivez le firewall » |
| `--cdrom …netinst.iso` | ISO d'installation | « attachez l'ISO » |

L'installation de Debian se fait ensuite dans la console de la VM : installation en mode texte, réseau en **DHCP** (adresse attendue `10.27.0.1xx`), partitionnement assisté sur le disque entier, sans environnement graphique.

**Critère de réussite :** la VM a un accès complet à Internet.

```bash
ip a                      # attendu : 10.27.0.1xx/24 (obtenue par le DHCP de pfSense)
ping -c 4 10.27.0.254     # attendu : réponses (la passerelle via le VLAN 270)
ping -c 4 www.google.com  # attendu : réponses (Internet et DNS fonctionnent)
```

> 📷 **Captures à ajouter :** `qm config 100`, puis `ip a` et les deux pings dans la VM.

---

## 7. Problèmes rencontrés et solutions

| # | Problème | Cause | Solution |
|---|---|---|---|
| 1 | La connexion RDP sur `193.190.65.82:33896` (port prévu pour les groupes 26 à 30) échoue | Serveur de rebond indisponible ou mal redirigé | Utilisation du port **33893** (jmps0003). Problème signalé à la professeure |
| 2 | Le mot de passe `admin` de pfSense est refusé | Mot de passe inconnu après l'installation | Console fwns2701 → option **3) Reset admin account and password** (figure 5), qui rétablit `admin / pfsense`. Changer ce mot de passe ensuite |
| 3 | `https://192.31.80.27:8006` : *connection timed out* | Faute de frappe : 192 au lieu de **172** | Recopier l'adresse depuis le plan d'adressage (section 2.3) |
| 4 | `https://172.31.80.27:8006` : *connection timed out*, alors que le ping fonctionne | Le serveur de rebond utilisé (33893) ne laisse probablement pas passer le port 8006 vers notre réseau | Configuration faite en ligne de commande (sections 5.4 à 6). En attente d'un accès via le rebond 33896 |
| 5 | `Test-NetConnection` : *command not found* | Le serveur de rebond tourne sous **Linux**, pas Windows | Utiliser les équivalents Linux (`ping`, `curl -k https://…:8006`) |
| 6 | Risque : mauvaise carte choisie à l'installation | Les noms vtnetX / ensX ne disent pas à quel réseau la carte est reliée | Toujours vérifier avec l'adresse **MAC** (section 2.4) |
| 7 | Risque : la VM a une IP mais pas Internet | Règle de pare-feu limitée à TCP, ou passerelle OPT2 incorrecte | Protocol = **Any** (section 4.8) et OPT2 en **10.27.0.254/24** (section 4.7) |
| 8 | Risque : `zpool create` signale « in use » | Mauvais disque choisi (le disque système) | `lsblk`, puis prendre les deux disques **sans partitions** (vdb, vdc) |

---

## 8. État d'avancement et conclusion

| Étape | Statut |
|---|---|
| Installation et configuration de pfSense (WAN, MGM, VLAN 270, règle, DHCP) | ✅ réalisé |
| Accès à pfSense depuis le serveur de rebond | ✅ réalisé (figure 6) |
| Installation de Proxmox VE sur hyps2701 | ✅ réalisé |
| Bridge vmnets, pool ZFS, ISO, validation du VLAN | 🔄 en cours (ligne de commande) |
| VM Debian avec accès Internet | ⏳ à faire |

Ce labo nous a permis de comprendre comment un hyperviseur relie les VM au réseau (les **Linux bridges**), comment isoler le trafic de plusieurs groupes sur un même réseau physique (les **VLAN**) et quel est le rôle du pare-feu comme passerelle. Nous retenons surtout l'importance de **vérifier les adresses MAC** et de **tenir à jour le plan d'adressage**, qui nous ont évité plusieurs erreurs.

---

## 9. Bibliographie

[1] S. Halin, *Network administration : Lab courses. Installation and discovery of the Proxmox hypervisor*, EPHEC, 2026 (énoncé du labo).

[2] Proxmox Server Solutions GmbH, *Proxmox VE Administration Guide*. https://pve.proxmox.com/pve-docs/pve-admin-guide.html

[3] Proxmox Server Solutions GmbH, *qm(1) et pvesh(1) : manuels des commandes*. https://pve.proxmox.com/pve-docs/qm.1.html, https://pve.proxmox.com/pve-docs/pvesh.1.html

[4] Proxmox Wiki, *Network Configuration*. https://pve.proxmox.com/wiki/Network_Configuration

[5] Netgate, *pfSense Plus and CE Documentation*. https://docs.netgate.com/pfsense/en/latest/

[6] Netgate, *Virtual LANs (VLANs)*. https://docs.netgate.com/pfsense/en/latest/vlan/index.html

[7] Proxmox Wiki, *ZFS on Linux*. https://pve.proxmox.com/wiki/ZFS_on_Linux

[8] Debian, *Debian netinst CD images*. https://www.debian.org/CD/netinst/
