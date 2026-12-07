# TP-pfSense-DHCP-SMB

# TP pfSense - DHCP, SMB, Active Directory et GPO

## 📝 Objectif du TP
Mettre en place une architecture réseau segmentée avec pfSense, un serveur Windows Server 2025 (DHCP, Active Directory, partage SMB) et un client. Valider le fonctionnement du DHCP Relay, des règles ACL (pare-feu), du partage de fichiers SMB et l'application de GPO.

## 🏗️ Architecture Réseau
| Élément | Rôle | Adresse IP |
| :--- | :--- | :--- |
| **pfSense (WAN)** | Accès Internet | DHCP (ex: 172.16.32.109) |
| **pfSense (LAN)** | Réseau Serveur / Admin | 192.168.1.1 /24 |
| **pfSense (LAN2)** | Réseau Client | 192.168.2.1 /24 |
| **Windows Server 2025** | DHCP, AD, SMB | 192.168.1.20 /24 |
| **Client (Mac/PC)** | Test DHCP, Ping, SMB | 192.168.2.100 (via DHCP) |

## 🛠️ Configuration réalisée

### 1. pfSense
*   **Interfaces** : WAN (igc0), LAN (igc1), LAN2 (igc2).
*   **DHCP Relay** : Activé sur LAN2 vers le serveur Windows (192.168.1.20).
*   **Règles ACL (Firewall > Rules > LAN2)** :
    *   DHCP (UDP 67) vers 192.168.1.20.
    *   SMB (TCP 445) vers 192.168.1.20.
    *   ICMP (Ping) vers 192.168.1.20.

### 2. Windows Server 2025
*   **Rôle DHCP** : Étendue LAN2_Scope (192.168.2.100 - 192.168.2.200), passerelle 192.168.2.1.
*   **Active Directory** : Domaine tp.local.
*   **Partage SMB** : Dossier C:\PartageSMB avec permissions L/E pour Tout le monde.

### 3. GPO (Stratégies de groupe)
*   **GPO_Client** liée au domaine tp.local.
*   **Papier peint** : Configuration utilisateur > Modèles d'administration > Bureau > Papier peint du Bureau (Activé, chemin C:\Windows\Web\Wallpaper\fond.jpg).
*   **Blocage du panneau de configuration** : Configuration utilisateur > Modèles d'administration > Panneau de configuration > Interdire l'accès (Activé).

### 4. Client (Test final)
*   **DHCP** : Obtention d'une IP en 192.168.2.100.
*   **ICMP** : Ping 192.168.1.20 fonctionnel.
*   **SMB** : Accès au partage via \\192.168.1.20\PartageSMB.
*   **GPO** : Papier peint affiché et panneau de configuration bloqué.

## ✅ Conclusion
Le TP est entièrement fonctionnel. Le DHCP Relay, les règles ACL, le partage SMB et les GPO sont validés.
