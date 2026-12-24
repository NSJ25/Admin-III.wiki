# Labo 5 : SNMP et LibreNMS


**Groupe 27** — Jérémie Nsenda, Oumou Fofana

**Dates :** 17 et 19 décembre 2026


## 1. Objectif

Installer un serveur de supervision LibreNMS et y ajouter nos deux serveurs Proxmox comme hôtes supervisés par SNMP.

## 2. Infrastructure

    Serveur de rebond
       │  http://172.31.80.227:8000  (LibreNMS)
       │  ssh -p 2222 -l oumou 172.31.80.227  (VM nms27)
       ▼
    ┌──────── réseau de management 172.31.80.0/24 ────────┐
    │  hyps2701 172.31.80.27     hyps2702 172.31.80.127   │
    │     snmpd UDP 161             snmpd UDP 161         │
    │              pfSense MGM 172.31.80.227              │
    └──────────────────────┬──────────────────────────────┘
                           │ NAT sortant + redirections de ports
    ┌──────────────────────┴─ VLAN 270 : 10.27.0.0/24 ────┐
    │              pfSense OPT2 10.27.0.254               │
    │       VM nms27 (Debian + Docker + LibreNMS)         │
    │                    10.27.0.40                       │
    └─────────────────────────────────────────────────────┘

| Machine | Adresse | Rôle |
|---|---|---|
| nms27 (VM 104) | 10.27.0.40/24, passerelle et DNS 10.27.0.254 | serveur LibreNMS (manager SNMP) |
| hyps2701 | 172.31.80.27 | agent SNMP |
| hyps2702 | 172.31.80.127 | agent SNMP |
| pfSense | 10.27.0.254 (OPT2) / 172.31.80.227 (MGM) | routeur entre les deux réseaux |

| Paramètre SNMP | Valeur |
|---|---|
| Communauté v2c (lecture seule) | `g27public` |
| Utilisateur v3 | `librenmsv3` |
| Authentification | SHA, `Auth-g27-2026` |
| Chiffrement | AES, `Priv-g27-2026` |

## 3. Prérequis

- Cluster Proxmox du labo 2 (`cluster-27`) avec le stockage `san-lvm`.
- pfSense du labo 1 avec l'interface OPT2 (VLAN 270) et l'accès Internet des VM.
- Bridge `vmnets` sur hyps2701.

Démarrage des machines sur le Proxmox de l'école : 4273 (pfSense), 4271 (hyps2701), 4272 (hyps2702).

![VM de l'école allumées](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-01-vms-ecole-allumees.png)

![Cluster avec les deux nœuds](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-02-cluster-deux-noeuds.png)

## 4. Création de la VM nms27

L'ISO `debian-13.7.0-amd64-netinst.iso` se trouve dans le stockage `local` de hyps2701.

![ISO Debian](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-04-iso-debian-local.png)

Créer VM sur hyps2701 :

| Onglet | Valeur |
|---|---|
| Général | VM ID 104, nom `nms27` |
| OS | stockage `local`, ISO Debian 13.7 |
| Disques | `san-lvm`, 32 Go |
| CPU / Mémoire | 2 cœurs / 4096 Mio |
| Réseau | pont `vmnets`, VLAN 270, VirtIO |

## 5. Installation de Debian

Graphical install : français, Belgique, clavier belge, nom `nms27`, utilisateur `oumou`, partitionnement assisté sur tout le disque, sans environnement de bureau, avec serveur SSH et utilitaires usuels, GRUB sur `/dev/sda`.

![Installateur Debian](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-05-installateur-debian.png)

Réseau configuré manuellement : adresse `10.27.0.40/24`, passerelle `10.27.0.254`, DNS `10.27.0.254`. Un serveur doit garder une adresse fixe pour que les redirections de pfSense fonctionnent.

![Configuration réseau manuelle](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-06-config-reseau-manuelle.png)

Vérification :

    ip -4 addr
    ping -c 3 deb.debian.org

![Adresse et accès Internet](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-08-ip-addr-ping.png)

## 6. Configuration de pfSense

Les Proxmox ont pour passerelle le routeur de l'école, qui ne connaît pas le réseau 10.27.0.0/24 : sans NAT, leurs réponses à nms27 seraient perdues. Le NAT sortant remplace l'adresse de nms27 par celle de pfSense (172.31.80.227), et les Proxmox répondent donc à pfSense.

### 6.1 NAT sortant

Firewall → NAT → Outbound → mode **Hybrid Outbound NAT** → Save → Apply Changes, puis Add :
Interface MGM, IPv4, protocole any, source `10.27.0.0/24`, destination `172.31.80.0/24`, traduction **MGM address**.

![NAT sortant](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-09-nat-sortant.png)

### 6.2 Redirections de ports

Firewall → NAT → Port Forward → Add, avec « Add associated filter rule » :

| Champ | Règle 1 (web) | Règle 2 (SSH) |
|---|---|---|
| Interface / Protocole | MGM / TCP | MGM / TCP |
| Destination | MGM address, port 8000 | MGM address, port 2222 |
| Redirection | 10.27.0.40, port 8000 | 10.27.0.40, port 22 |

![Redirections de ports](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-10-redirections-ports.png)

## 7. Installation de LibreNMS (Docker)

Depuis le serveur de rebond :

    ssh -p 2222 -l oumou 172.31.80.227
    su -

Installation de Docker :

    apt update
    apt -y install curl unzip snmp
    curl -fsSL https://get.docker.com -o d.sh
    sh d.sh

Configuration officielle de LibreNMS pour Docker :

    mkdir -p /opt/librenms-docker
    cd /opt/librenms-docker
    curl -L -o docker.zip https://github.com/librenms/docker/archive/refs/heads/master.zip
    unzip docker.zip
    cd docker-master/examples/compose
    sed -i 's|^TZ=.*|TZ=Europe/Brussels|' .env
    sed -i 's|^MYSQL_PASSWORD=.*|MYSQL_PASSWORD=Nms-g27-Db!2026|' .env
    docker compose up -d
    docker compose ps

Les deux commandes `sed` règlent le fuseau horaire et remplacent le mot de passe de la base de données, celui de l'exemple étant public.

![Conteneurs démarrés](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-11-docker-compose-ps.png)

Dans le navigateur : `http://172.31.80.227:8000` → création du compte administrateur → ⚙ → Validate Config.

![Validate Config 1](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-12-librenms-validate-1.png)

![Validate Config 2](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-13-librenms-validate-2.png)

## 8. Activation de SNMP sur les Proxmox

Sur hyps2701 puis sur hyps2702 (Nœud → Shell) :

    apt update
    apt -y install snmpd snmp tcpdump

    cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.origine
    cat > /etc/snmp/snmpd.conf <<'EOF'
    agentaddress udp:161
    rocommunity g27public 172.31.80.0/24
    rouser librenmsv3 priv
    sysLocation EPHEC - Labo Admin III - groupe 27
    sysContact Groupe 27
    EOF

    systemctl stop snmpd
    echo 'createUser librenmsv3 SHA "Auth-g27-2026" AES "Priv-g27-2026"' >> /var/lib/snmp/snmpd.conf
    systemctl enable snmpd
    systemctl start snmpd

| Ligne | Rôle |
|---|---|
| `agentaddress udp:161` | écoute sur toutes les interfaces, port UDP 161 |
| `rocommunity g27public 172.31.80.0/24` | lecture seule en v2c, uniquement depuis le réseau de management |
| `rouser librenmsv3 priv` | utilisateur v3, authentifié et chiffré |
| `createUser …` | crée l'utilisateur v3 avec ses deux mots de passe (SHA et AES) |

Vérification (sur hyps2702 avec `172.31.80.127`) :

    systemctl status snmpd --no-pager
    snmpwalk -v2c -c g27public 172.31.80.27 1.3.6.1.2.1.1

![snmpd sur hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-15-snmpd-hyps2701.png)

![snmpwalk sur hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-16-snmpwalk-hyps2701.png)

![snmpd sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-17-snmpd-hyps2702.png)

![snmpwalk sur hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-18-snmpwalk-hyps2702.png)

## 9. Ajout des Proxmox dans LibreNMS

### 9.1 Test depuis nms27

    snmpwalk -v2c -c g27public 172.31.80.27 1.3.6.1.2.1.1
    snmpwalk -v2c -c g27public 172.31.80.127 1.3.6.1.2.1.1
    snmpget -v3 -l authPriv -u librenmsv3 -a SHA -A 'Auth-g27-2026' -x AES -X 'Priv-g27-2026' 172.31.80.27 1.3.6.1.2.1.1.5.0

![snmpwalk v2c hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-19-snmpwalk-v2c-hyps2701.png)

![snmpwalk v2c hyps2702](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-20-snmpwalk-v2c-hyps2702.png)

![snmpget v3](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-21-snmpget-v3.png)

### 9.2 hyps2701 en SNMPv2c

Devices → Add Device → `172.31.80.27`. Credentials : **Create New Secret**, type « SNMP v1/v2c Community », communauté `g27public`. Settings : v2c, UDP, port 161.

![Méthodes de relevé](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-22-ajout-polling-methods.png)

![Secret v2c](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-23-ajout-secret-v2c.png)

![Paramètres SNMP](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-24-ajout-settings.png)

![hyps2701 ajouté](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-25-hyps2701-ajoute.png)

### 9.3 hyps2702 en SNMPv3

Devices → Add Device → `172.31.80.127`. Credentials : **Create New Secret**, type SNMPv3, niveau authPriv, utilisateur `librenmsv3`, SHA `Auth-g27-2026`, AES `Priv-g27-2026`. Settings : v3, UDP, port 161.

![hyps2702 ajouté en v3](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-26-hyps2702-ajoute-v3.png)

### 9.4 Résultat

Les deux Proxmox sont supervisés et apparaissent en vert. LibreNMS relève le trafic de chaque interface réseau.

![Liste des appareils](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-27-liste-appareils.png)

![Ports de hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-28-ports-hyps2701.png)


## 10. Captures Wireshark

### 10.1 Enregistrement du trafic

Sur hyps2701 (Shell), `tcpdump` enregistre les paquets SNMP pendant que nms27 envoie ses requêtes :

    tcpdump -i vmbr0 -nn -w /root/snmp-v2c.pcap udp port 161
    (sur nms27 : snmpwalk v2c, puis Ctrl+C sur hyps2701)

    tcpdump -i vmbr0 -nn -w /root/snmp-v3.pcap udp port 161
    (sur nms27 : snmpget v3, puis Ctrl+C sur hyps2701)

    tcpdump -U -i lo -nn -w /root/snmp-trap.pcap udp port 162 &
    sleep 2
    snmptrap -v 2c -c g27public 127.0.0.1 '' 1.3.6.1.6.3.1.1.5.3 1.3.6.1.2.1.2.2.1.1.2 i 2
    sleep 2
    kill %1

| Option | Rôle |
|---|---|
| `-i vmbr0` / `-i lo` | interface écoutée (réseau de management / boucle locale) |
| `-nn` | n'affiche pas de noms, seulement les adresses et les ports |
| `-w fichier.pcap` | enregistre dans un fichier lisible par Wireshark |
| `udp port 161` / `udp port 162` | ne garde que les requêtes SNMP / les traps |

Le fichier v2c contient aussi les relevés de LibreNMS, effectués au même moment.

![tcpdump sur hyps2701](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-29-tcpdump-hyps2701.png)

*Figure – Enregistrement des trois captures sur hyps2701*

Wireshark n'étant pas installé sur le serveur de rebond, les fichiers y ont été copiés avec `scp`, puis ouverts sur un autre poste.

    scp root@172.31.80.27:/root/snmp-*.pcap ~/

![Copie des fichiers pcap](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-30-scp-fichiers-pcap.png)

*Figure – Récupération des fichiers de capture*

### 10.2 SNMPv2c

Filtre `snmp`, paquet n° 10 (`get-response 1.3.6.1.2.1.1.5.0`). Port source 161 (l'agent), port de destination choisi au hasard par le manager. La communauté `g27public` et la valeur `hyps2701` sont lisibles en clair.

![Wireshark SNMPv2c](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-31-wireshark-v2c.png)

*Figure – Réponse SNMPv2c : communauté et valeur en clair*

### 10.3 SNMPv3

La capture contient 4 paquets. Les deux premiers forment la découverte : le `get-request` n'a ni utilisateur ni chiffrement (flags Encrypted et Authenticated à 0), et l'agent répond par un `report` qui donne son `msgAuthoritativeEngineID`, `EngineBoots` et `EngineTime`.

![Wireshark SNMPv3 découverte](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-32-wireshark-v3-decouverte.png)

*Figure – SNMPv3 : paquet de découverte*

Les deux suivants sont la requête et la réponse réelles : `msgFlags: 07` (Reportable, Encrypted, Authenticated), `msgUserName: librenmsv3`, `msgAuthenticationParameters` (signature SHA), `msgPrivacyParameters` (paramètre du chiffrement AES) et `msgData: encryptedPDU` : le contenu n'est pas lisible.

![Wireshark SNMPv3 chiffré](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-33-wireshark-v3-chiffre.png)

*Figure – SNMPv3 : requête authentifiée et chiffrée*

### 10.4 Trap

Un seul paquet, vers le port **162**, de type `snmpV2-trap`, sans réponse. Il contient `sysUpTime` (1.3.6.1.2.1.1.3.0), `snmpTrapOID` (1.3.6.1.6.3.1.1.4.1.0) = `1.3.6.1.6.3.1.1.5.3` (linkDown) et l'interface concernée `ifIndex` (1.3.6.1.2.1.2.2.1.1.2) = 2. Envoyé en v2c, il transporte la communauté en clair.

![Wireshark trap](https://github.com/NSJ25/Admin-III/raw/main/images/tp5-34-wireshark-trap.png)

*Figure – Trap SNMPv2c linkDown*

| Message | Sens | Port de destination |
|---|---|---|
| requête (get, get-next) | manager → agent | 161 |
| réponse (get-response, report) | agent → manager | port choisi par le manager |
| trap | agent → manager | 162 |

## 11. Erreur possible

| Problème | Cause | Solution |
|---|---|---|
| `apt install snmpd` sur hyps2701 : « You don't have enough free space in /var/cache/apt/archives » | disque système du Proxmox (6,5 Go) plein à 99 % | `apt clean`, puis `df -h /` pour voir la place libre et `du -xh -d2 /var` pour trouver ce qui la prend ; ici, un fichier temporaire `/var/tmp/pveupload-…` de 1,2 Go, reste d'un envoi interrompu, a été supprimé, puis l'installation a été relancée |


## Bibliographie

- LibreNMS, documentation officielle : https://docs.librenms.org
- LibreNMS, image Docker et fichiers compose : https://github.com/librenms/docker
- Net-SNMP, pages de manuel (snmpd.conf, snmpwalk, snmpget, snmptrap) : http://www.net-snmp.org/docs/man/
- Docker, installation sur Debian : https://docs.docker.com/engine/install/debian/
- Debian, images d'installation : https://www.debian.org/distrib/netinst
- Netgate, pfSense – Outbound NAT : https://docs.netgate.com/pfsense/en/latest/nat/outbound.html
- Wireshark, documentation : https://www.wireshark.org/docs/
- RFC 3414 – User-based Security Model (USM) pour SNMPv3 : https://www.rfc-editor.org/rfc/rfc3414
- RFC 3416 – Opérations du protocole SNMPv2 (get, get-next, trap) : https://www.rfc-editor.org/rfc/rfc3416
- RFC 3418 – MIB pour SNMP (sysUpTime, snmpTrapOID) : https://www.rfc-editor.org/rfc/rfc3418

## Utilisation de l'IA

Un assistant IA nous a aidés à réaliser certaines parties du TP et à rédiger la documentation.