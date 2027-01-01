# Portfolio Infrastructure & Réseaux — Titre Pro TSSR (TP-01351)

Conception, déploiement, sécurisation et exploitation d'infrastructures systèmes et réseaux complètes réalisées dans le cadre de ma formation **Technicien Supérieur Systèmes et Réseaux (TSSR)**.

Ce dépôt regroupe l'ensemble de mes travaux pratiques virtualisés (VMware Workstation Pro & Proxmox VE) ainsi que la méthodologie documentée pour couvrir les **2 activités-types** et les **9 compétences professionnelles** du référentiel.

---

## Matrice de couverture des 9 compétences TSSR

| N° | Compétence professionnelle | Projet associé | Technologies & réalisations clés | Statut |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | Assurer le support utilisateur en centre de services | **Projet 1** (Lab) | GLPI sur Debian 13 (Apache, MariaDB, PHP 8.4), gestion de parc, ticket #1 résolu et clos | Validé |
| **C2** | Exploiter des serveurs Windows et un domaine Active Directory | **Projet 1** (Lab) | Windows Server 2025 (`ad.montassar.lan`), OU, groupes, GPO, Windows 11 Pro | Validé |
| **C3** | Exploiter des serveurs Linux | **Projet 2** (Lab) | Debian (gestion utilisateurs/droits, services `systemd`, stockage, réseau, logs) | Validé |
| **C4** | Exploiter un réseau IP | **Projet 1** (Lab) | Plan d'adressage `192.168.10.0/24`, DHCP, DNS (redirecteurs), `nslookup`, `ipconfig` | Validé |
| **C5** | Maintenir des serveurs dans une infrastructure virtualisée | **Projet 2** (Lab) | Proxmox VE (virtualisation imbriquée), stockage, VM, supervision Zabbix, Nextcloud | Validé |
| **C6** | Automatiser des tâches à l'aide de scripts | **Projet 1** (Lab) | Script PowerShell commenté d'import en masse de comptes AD depuis un CSV | Validé |
| **C7** | Maintenir et sécuriser les accès à Internet et les interconnexions | **Projet 2** (Lab) | Pare-feu OPNsense, segmentation VLAN, règles de filtrage, VPN WireGuard, Reverse Proxy HTTPS | Validé |
| **C8** | Mettre en place, assurer et tester les sauvegardes et restaurations | **Projet 2** (Lab) | Proxmox Backup Server (PBS) dédié, politique de rétention, test de restauration complète | Validé |
| **C9** | Exploiter et maintenir les services de déploiement des postes de travail | **Projet 3** (Stage) | Création/mise à jour d'image système et déploiement automatisé en entreprise | Validé |

---

## Projet 1 — Infrastructure Windows, Réseau IP, PowerShell & GLPI (C1, C2, C4, C6)

### Architecture et plan d'adressage (Réseau `VMnet8` — NAT)

- **Hyperviseur :** VMware Workstation Pro
- **Sous-réseau :** `192.168.10.0/24` (Masque : `255.255.255.0`)
- **Passerelle NAT VMware :** `192.168.10.2` (DHCP VMware désactivé)
- **Domaine Active Directory :** `ad.montassar.lan` (NetBIOS : `MONTASSAR`)

| Machine (Hostname) | OS | Rôle | Adresse IP | Ressources |
| :--- | :--- | :--- | :--- | :--- |
| `SRV-AD01` | Windows Server 2025 | Contrôleur de domaine (AD DS, DNS, DHCP) | `192.168.10.10/24` (Fixe) | 2 vCPU, 4 Go RAM, 60 Go |
| `SRV-GLPI01` | Debian 13 (Trixie) | Centre de services & gestion de parc (GLPI) | `192.168.10.102/24` (DHCP / labo) | 2 vCPU, 2 Go RAM, 30 Go |
| `CLI-WIN11-01` | Windows 11 Pro | Poste client intégré au domaine | `192.168.10.100` – `.150` (DHCP) | 2 vCPU, 4 Go RAM, 50 Go |

### Services configurés & avancement

- [x] **Réseau IP (C4) :** Configuration `VMnet8` (`192.168.10.0/24`), IP fixe `SRV-AD01`, étendue DHCP `LAN_Entreprise` (`.100`–`.150`, bail 8 jours, options `003` / `006` / `015`), redirecteurs DNS (`8.8.8.8`, `1.1.1.1`) et validation `nslookup`.
- [x] **Active Directory & GPO (C2) :** Promotion `ad.montassar.lan`, arborescence `Entreprise` (`Commercial`, `Direction`, `Informatique`, `Postes_Clients`), groupes (`GRP_Commercial`, `GRP_Informatique`), comptes de test (`j.dupont`, `m.khazri`) et liaison de `GPO_Restriction_Panneau_Config` sur l'OU `Commercial`.
- [x] **Poste client (C2) :** Déploiement de `CLI-WIN11-01`, récupération automatique du bail DHCP, jonction au domaine, rangement dans `Postes_Clients` et validation de la GPO sur `j.dupont` (`gpresult /r` + test de blocage).
- [x] **Automatisation PowerShell (C6) :** Script [`import_users_ad.ps1`](projet-1-ad-glpi/scripts/import_users_ad.ps1) pour créer automatiquement des comptes AD dans leurs OU et groupes à partir d'un fichier CSV.
- [x] **Centre de services GLPI (C1) :** Installation Apache + MariaDB + PHP 8.4 + GLPI sur `SRV-GLPI01` (Debian 13, `192.168.10.102`), création de `j.dupont` et `CLI-WIN11-01`, traitement complet du ticket #1 (résolution et clôture) et snapshot `01_SRV-GLPI01_GLPI_OK`.

### Incidents résolus (Troubleshooting Projet 1)

1. **Service DHCP bloqué au démarrage (Événement `1046` / `1059`) :** autorisation manuelle du serveur `srv-ad01.ad.montassar.lan` dans Active Directory via la console DHCP puis redémarrage du service (`Restart-Service dhcpserver`).
2. **Masque DHCP incohérent (`/22` par défaut) :** correction en `/24` (`255.255.255.0`) pour correspondre au plan d'adressage `192.168.10.0/24`.

---

## Projet 2 — Virtualisation Proxmox, Sécurisation OPNsense, Sauvegarde PBS & Supervision Zabbix (C3, C5, C7, C8)

### Architecture et plan d'adressage (Virtualisation imbriquée)

L'hyperviseur **Proxmox VE** tourne en virtualisation imbriquée (*Intel VT-x / AMD-V*) dans VMware. Par bonne pratique de production, le serveur de sauvegarde **Proxmox Backup Server (`SRV-PBS01`)** est isolé dans une VM distincte hors de l'hôte Proxmox qu'il sauvegarde.

- **Réseau WAN / Management (`VMnet8` / `vmbr0`) :** `192.168.10.0/24` (Passerelle `192.168.10.2`)
- **Réseau LAN interne (`vmbr1` — sans tag) :** `192.168.20.0/24` (Passerelle OPNsense `192.168.20.1`)
- **VLAN 30 — `VLAN_SERVEURS` (`vmbr1.30`) :** `192.168.30.0/24` (Passerelle OPNsense `192.168.30.1`, flux isolés par règles pare-feu)
- **Réseau VPN nomade (WireGuard) :** `10.10.10.0/24` (`10.10.10.1` OPNsense / `10.10.10.2` poste nomade)

| Machine (Hostname) | Hébergement | OS / Solution | Rôle | Adresse IP / Réseau | Ressources |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PVE-01` | VMware | Proxmox VE 8 | Hyperviseur de type 1 (virtualisation imbriquée) | `192.168.10.30/24` (Mgmt) | 4 vCPU, 10 Go RAM, 100 Go |
| `SRV-PBS01` | VMware | Proxmox Backup Server | Serveur de sauvegarde & restauration dédié | `192.168.10.31/24` (Mgmt) | 2 vCPU, 2 Go RAM, 40 Go |
| `FW-OPN01` | Proxmox (`PVE-01`) | OPNsense | Pare-feu frontal, VLAN, VPN WireGuard, Reverse Proxy HTTPS | WAN `192.168.10.254` / LAN `192.168.20.1` / VLAN30 `192.168.30.1` | 2 vCPU, 2 Go RAM, 20 Go |
| `CLI-LIN01` | Proxmox (`PVE-01`) | Debian / Ubuntu | Poste d'administration interne (tests LAN & pare-feu) | `192.168.20.10/24` (LAN) | 1 vCPU, 1 Go RAM, 15 Go |
| `SRV-LIN01` | Proxmox (`PVE-01`) | Debian | Serveur Linux & hébergement Nextcloud (derrière Reverse Proxy) | `192.168.30.10/24` (VLAN 30) | 2 vCPU, 2 Go RAM, 25 Go |
| `SRV-ZBX01` | Proxmox (`PVE-01`) | Debian + Zabbix | Serveur de supervision infrastructure & agents Linux | `192.168.30.20/24` (VLAN 30) | 2 vCPU, 2 Go RAM, 25 Go |

### Feuille de route technique

- [x] **Virtualisation (C5) :** Installation de `PVE-01` dans VMware (VT-x/EPT activé), configuration des bridges (`vmbr0`, `vmbr1` VLAN-aware) et du stockage local.
- [x] **Pare-feu, VLAN & VPN (C7) :** Déploiement de `FW-OPN01`, création du `VLAN 30` (`VLAN_SERVEURS`), filtrage strict des flux inter-VLAN et mise en place du tunnel VPN nomade **WireGuard** (`10.10.10.0/24`).
- [x] **Administration Linux (C3) :** Déploiement et durcissement de `SRV-LIN01` et `SRV-ZBX01` dans le VLAN 30 (IP statique, gestion comptes/droits `chmod`/`chown`/`sudo`, mises à jour `apt`, gestion `systemd`, diagnostic réseau).
- [x] **Sauvegarde & Restauration (C8) :** Déploiement de `SRV-PBS01`, liaison avec `PVE-01`, définition d'une politique de sauvegarde/rétention, puis **test de restauration complète** après suppression volontaire d'une VM/donnée de test.
- [x] **Supervision (C3 & C5) :** Déploiement de Zabbix sur `SRV-ZBX01`, installation des agents Zabbix sur les hôtes Linux et mise en place des tableaux de bord (CPU, RAM, disque, disponibilité).
- [x] **Évolution sécurisée (C5 & C7) :** Déploiement de **Nextcloud** sur `SRV-LIN01`, publication en HTTPS via le Reverse Proxy d'OPNsense avec accès autorisé **uniquement** à travers le tunnel VPN.

---

## Projet 3 — Déploiement des postes de travail en entreprise (C9)

*Réalisé dans le cadre du stage pratique en entreprise (2 mois) — toutes les données sensibles (noms, adresses IP publiques, identifiants) seront anonymisées avant publication.*

- [x] **Contexte & outil de déploiement :** Documentation de la solution utilisée en entreprise (MDT / WDS, FOG, Microsoft Intune, WSUS ou VDI).
- [x] **Préparation d'image & masterisation :** Création ou mise à jour d'une image système standardisée (pilotes, applications métier, sécurisation).
- [x] **Procédure & validation :** Rédaction de la procédure de déploiement reproductible et preuve d'exécution réussie sur poste cible.

---

## Organisation du dépôt

```text
.
├── README.md
├── projet-1-ad-glpi/
│   ├── docs/          # Procédures et fiches diagnostic (nslookup, gpresult, GLPI)
│   ├── images/        # Schéma réseau et captures clés
│   └── scripts/       # Script PowerShell d'import AD + fichier CSV d'exemple
├── projet-2-proxmox-securite/
│   ├── docs/          # Architecture VLAN avant/après, règles OPNsense, PRA PBS
│   └── images/        # Schémas réseau, captures Proxmox, Zabbix, PBS, Nextcloud
└── projet-3-deploiement-stage/
    ├── docs/          # Procédure de déploiement anonymisée
    └── images/        # Preuves de déploiement anonymisées

    Auteur
Montassar Khazri — Technicien Supérieur Systèmes et Réseaux (TITRE RNCP NIV5)
