Labo 5 : SNMP et LibreNMS


**Groupe 27** — Jérémie Nsenda, Oumou Fofana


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