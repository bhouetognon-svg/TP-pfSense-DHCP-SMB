# TP pfSense - DHCP, SMB, Active Directory et GPO

## 📝 Objectif du TP
Mettre en place une architecture réseau segmentée avec pfSense, un serveur Windows Server 2025 (DHCP, AD, SMB) et un client.

## 🏗️ Architecture Réseau

| Équipement | Interface | Adresse |
|---|---|---|
| pfSense | WAN (igc0 / ETH0) | DHCP du réseau amont |
| pfSense | LAN (igc1 / ETH1) | 192.168.1.1/24 |
| pfSense | LAN2 (igc2 / ETH2) | 192.168.2.1/24 |
| Windows Server 2025 (VM VMware) | LAN | 192.168.1.20 |
| Client | LAN2 | DHCP (192.168.2.100 et suivantes) |

![Plan d'adressage](captures/complement/02_plan_adressage.jpg)

## 🧰 Matériel et logiciels
*   Boîtier pfSense 4 ports, pfSense CE 2.8.1.
*   PC Dell sous Debian avec VMware Workstation et la VM Windows Server 2025.
*   Client Windows branché sur le LAN2.

![Ports du boîtier pfSense](captures/complement/04_pfsense_ports_ETH.jpg)
![Face avant du boîtier](captures/complement/05_pfsense_face_avant.jpg)
![Console pfSense : interfaces](captures/complement/06_pfsense_console_interfaces.jpg)
![Console pfSense : ping vers le LAN](captures/complement/07_pfsense_console_ping_lan.jpg)

## 🛠️ Configuration réalisée

### 1. pfSense
*   Interfaces : WAN en DHCP, LAN en 192.168.1.1/24, LAN2 en 192.168.2.1/24.
*   Serveur DHCP de pfSense désactivé sur LAN et LAN2 (nécessaire pour utiliser le relais).
*   DHCP Relay sur LAN2 vers le Windows Server (192.168.1.20).
*   Règles ACL sur LAN2 :

| Protocole | Source | Destination | Port | Rôle |
|---|---|---|---|---|
| ICMP | LAN2 subnets | 192.168.1.20 | * | Ping |
| TCP | LAN2 subnets | 192.168.1.20 | 445 | SMB |
| UDP | LAN2 subnets | 192.168.1.20 | 67 | DHCP |

Tout le reste est bloqué par la règle implicite de pfSense.

![Règles ACL LAN2](captures/01_pfsense_acl.png)

### 2. Windows Server
*   VM VMware avec carte réseau en pont (Bridged) sur l'Ethernet du Dell.
*   IP fixe 192.168.1.20/24, passerelle 192.168.1.1.
*   Installation du rôle DHCP et création de l'étendue 192.168.2.100 - 192.168.2.200 (routeur 192.168.2.1, DNS 192.168.1.20).
*   Installation d'Active Directory, domaine `tp.local`.
*   Création du partage SMB avec permissions L/E.

![VM Windows Server](captures/complement/09_vmware_vm_windows_server.png)
![Domaine tp.local](captures/03_winserver_ad.png)
![Partage avancé](captures/04_winserver_smb.png)
![Contenu du dossier partagé](captures/complement/12_partage_dossier_contenu.png)
![Sécurité du dossier](captures/complement/14_securite_dossier.png)
![Autorisations du partage](captures/complement/15_autorisations_partage.png)

### 3. GPO (stratégie `GPO_Client`)
*   Papier peint du Bureau : chemin `C:\Windows\Web\Wallpaper\fond.jpg`, style Ajuster.
*   Blocage de l'accès au panneau de configuration.

![Éditeur de la GPO](captures/complement/11_gpo_editeur_gpo_client.png)
![Paramètre Papier peint du Bureau](captures/complement/16_gpo_papier_peint_parametre.png)
![GPO papier peint activée](captures/05_gpo_papierpeint.png)

### 4. Client
*   Intégré au domaine `tp.local`.
*   Reçoit son adresse IP du DHCP du serveur, par le relais pfSense.

## ✅ Tests et validation
*   Le client reçoit une adresse en 192.168.2.x.
*   `ping 192.168.1.20` fonctionne depuis le client.
*   Le partage `\\192.168.1.20` est accessible depuis le client.
*   Le papier peint de la GPO est appliqué.
*   Le panneau de configuration est bloqué.
*   Les flux hors DHCP, SMB et ICMP sont refusés par pfSense.

## 📸 Preuves (Captures d'écran)

![Bureau avec le papier peint appliqué](captures/10_bureau_papierpeint.png)

<!-- A décommenter quand les captures sont ajoutées :
![Étendue DHCP](captures/02_winserver_dhcp.png)
![GPO blocage du panneau de configuration](captures/06_gpo_blocage.png)
![IP du client](captures/07_client_ip.png)
![Ping depuis le client](captures/08_client_ping.png)
![Accès SMB depuis le client](captures/09_client_smb.png)
-->

## 📋 Fiche de situation et notes

![Fiche de situation](captures/complement/01_fiche_situation.jpg)
![Notes AD et GPO](captures/complement/03_notes_AD_GPO.jpg)

## 🧩 Difficultés rencontrées
*   **VMware** : le Secure Boot refusait les modules `vmmon` et `vmnet`. Il a été désactivé dans le BIOS, après installation des en-têtes du noyau (`linux-headers`).
*   **Interface web pfSense** : le HTTPS expirait, l'accès s'est fait en HTTP.
*   **Dell** : IP statique 192.168.1.2/24 sur l'Ethernet, avec le Wi-Fi coupé pendant les tests.

## 📁 Organisation du dépôt
```
TP-pfSense-DHCP-SMB/
├── README.md
├── dell/
│   └── reseau.md
└── captures/
    ├── 01_pfsense_acl.png ... 10_bureau_papierpeint.png
    └── complement/    (notes, photos du boîtier, autres captures)
```

## 🔒 Remarques
*   Le mot de passe par défaut de pfSense doit être changé.
*   Aucun mot de passe ni token n'est publié dans ce dépôt.
