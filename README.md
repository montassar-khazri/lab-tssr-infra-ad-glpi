# Infrastructure Active Directory, Réseau IP, PowerShell & GLPI (Lab TSSR)

Déploiement complet d'une infrastructure systèmes et réseaux d'entreprise virtualisée sous **VMware Workstation Pro**, réalisée dans le cadre de ma préparation au titre professionnel **Technicien Supérieur Systèmes et Réseaux (TSSR)**.

## Objectifs du projet

- Concevoir et documenter un plan d'adressage IPv4 privé isolé avec accès Internet contrôlé (NAT).
- Déployer un contrôleur de domaine **Active Directory (AD DS)** avec services **DNS** et **DHCP** intégrés.
- Structurer l'annuaire (Unités d'Organisation, groupes de sécurité) et sécuriser les postes via **GPO**.
- Intégrer un poste client **Windows 11 Pro** au domaine et valider les stratégies appliquées.
- Automatiser l'administration des comptes utilisateurs avec **PowerShell** (import CSV).
- Déployer un outil de gestion d'incidents et de parc informatique (**GLPI** sur Debian 12).

---

## Architecture et plan d'adressage

- **Hyperviseur :** VMware Workstation Pro
- **Réseau virtuel :** `VMnet8` (NAT) — `192.168.10.0/24` (Masque : `255.255.255.0`)
- **Passerelle NAT VMware :** `192.168.10.2` (DHCP VMware désactivé)
- **Domaine Active Directory :** `ad.montassar.lan` (NetBIOS : `MONTASSAR`)

| Machine (Hostname) | Système d'exploitation | Rôle | Adresse IP | Ressources |
| :--- | :--- | :--- | :--- | :--- |
| `SRV-AD01` | Windows Server 2025 | Contrôleur de domaine (AD DS, DNS, DHCP) | `192.168.10.10` (Fixe) | 2 vCPU, 4 Go RAM, 60 Go |
| `SRV-GLPI01` | Debian 12 | Centre de services (GLPI) *(à déployer)* | `192.168.10.20` (Fixe) | 2 vCPU, 2 Go RAM, 30 Go |
| `CLI-WIN11-01` | Windows 11 Pro | Poste client intégré au domaine | `192.168.10.100` – `.150` (DHCP) | 2 vCPU, 4 Go RAM, 50 Go |

> **Schéma réseau :** *(À ajouter dans `/images/schema_reseau.png`)*
> `![Schéma réseau du labo](images/schema_reseau.png)`

---

## Avancement des déploiements

- [x] Configuration du réseau virtuel `VMnet8` et désactivation du DHCP VMware
- [x] Installation et configuration IP statique de `SRV-AD01`
- [x] Promotion du contrôleur de domaine `ad.montassar.lan`
- [x] Configuration de l'étendue DHCP `LAN_Entreprise` (`192.168.10.100` – `192.168.10.150`)
- [x] Configuration des redirecteurs DNS (`8.8.8.8`, `1.1.1.1`) et tests `nslookup`
- [x] Création de l'arborescence AD (`Entreprise` → `Commercial`, `Direction`, `Informatique`, `Postes_Clients`)
- [x] Création et liaison de `GPO_Restriction_Panneau_Config` sur l'OU `Commercial`
- [ ] Installation et jonction au domaine du poste client `CLI-WIN11-01` + validation `gpresult /r`
- [ ] Automatisation PowerShell (création en masse de comptes AD depuis CSV)
- [ ] Déploiement de GLPI sur `SRV-GLPI01` et traitement d'un cycle complet de ticket

---

## Détails techniques clés

### 1. Services réseau (DHCP & DNS)
- **Étendue DHCP `LAN_Entreprise` :** plage `192.168.10.100` à `192.168.10.150` (`/24`), bail de 8 jours.
- **Options diffusées :** Routeur (`003`) → `192.168.10.2` | Serveur DNS (`006`) → `192.168.10.10` | Nom de domaine (`015`) → `ad.montassar.lan`.
- **Résolution DNS :** zone interne intégrée à Active Directory + redirecteurs externes (`8.8.8.8`, `1.1.1.1`) pour isoler la carte réseau du contrôleur de domaine sur `192.168.10.10` / `127.0.0.1`.

### 2. Organisation Active Directory & GPO
- **Arborescence :**
  - `ad.montassar.lan` → `Entreprise`
    - `Commercial` (`GRP_Commercial`, `j.dupont`)
    - `Informatique` (`GRP_Informatique`, `m.khazri`)
    - `Direction`
    - `Postes_Clients`
- **Stratégie de groupe (`GPO_Restriction_Panneau_Config`) :**
  - **Cible :** liée uniquement à l'OU `Commercial` (afin de ne pas impacter les administrateurs).
  - **Paramètre :** `Configuration utilisateur > Stratégies > Modèles d'administration > Panneau de configuration > Interdire l'accès au Panneau de configuration et à l'application Paramètres du PC` → **Activé**.

### 3. Automatisation PowerShell *(à compléter à l'étape 8)*
- Script disponible dans [`/scripts/import_users_ad.ps1`](scripts/import_users_ad.ps1) avec fichier modèle [`/scripts/utilisateurs.csv`](scripts/utilisateurs.csv).

---

## Incidents rencontrés et résolutions (Troubleshooting)

Documenter les anomalies résolues en labo fait partie intégrante de la démarche d'exploitation :

1. **Service DHCP refusant de démarrer (ID d'événement `1046`)**
   - **Symptôme :** Aucun bandeau de post-configuration visible dans le Gestionnaire de serveur ; erreurs `1046` et `1059` dans le journal Système.
   - **Cause :** Serveur DHCP non autorisé dans l'annuaire Active Directory.
   - **Résolution :** Autorisation manuelle du serveur `srv-ad01.ad.montassar.lan` depuis la console DHCP puis redémarrage du service (`Restart-Service dhcpserver`).
2. **Incohérence de masque de sous-réseau lors de la création de l'étendue DHCP**
   - **Symptôme :** Longueur de préfixe initialisée par défaut sur `/22` (`255.255.252.0`).
   - **Résolution :** Correction immédiate en `/24` (`255.255.255.0`) pour garantir la cohérence avec le plan d'adressage `192.168.10.0/24` de `VMnet8`.

---

## Structure du dépôt

```text
.
├── README.md
├── docs/          # Procédures et fiches de diagnostic (nslookup, gpresult, GLPI)
├── images/        # Captures clés et schéma réseau
└── scripts/       # Scripts PowerShell et fichiers CSV d'exemple
```

---

## Auteur

**Montassar Khazri** — Technicien Supérieur Systèmes et Réseaux (TSSR)
