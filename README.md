# Learning Labs : Réseaux & Cybersécurité (SOC L1)

## 1. Objectif de ce dépôt
Afin d'illustrer ma démarche d'apprentissage concret vers le métier d'Analyste SOC Niveau 1, et pour maintenir une pratique régulière visible, vous trouverez ici mes dépôts de travaux pratiques détaillant mes laboratoires en réseau et en cybersécurité, à partir des formations suivantes :
* **Cisco Junior Cybersecurity Analyst** (en cours):
    * Networking Basics (*certificat obtenu le 25/11/26*)
    * Networking devices and Initial Configuration (*certificat obtenu le 28/11/26*)
    * Introduction to Cybersecurity (*certificat obtenu le 29/11/26*)
    * Endpoint Security* (*certificat obtenu le 05/12/26*)
    * **Network Defense** (actuellement ici)
    * Cyber Threat Management

* **Alertes LetsDefend (en cours)**
---
## 2. Index des labs réalisés
### Réseaux 
| Lab | Titre | Date |
| ----| ----- | ---- |
| **[Lab07](./01-network-labs/07-DNS-TCP-HTTP-message-analysis-Wireshark/)** | Analyse des échanges DNS, TCP et HTTP avec Wireshark, Win11 Entreprise et Proxmox VE | 28/11/26 |
| **[Lab06](./01-network-labs/06-ARP-frames-analysis-Wireshark/)** | Analyse de trames ARP avec Wireshark, Win11 Entreprise et Proxmox VE | 27/11/26 |
| **[Lab05](./01-network-labs/05-ARP-frames-inspection-Wireshark/)** | Examen de trames ARP avec Wireshark, Win11 Entreprise et Proxmox VE | 26/11/26 |
| **[Lab04](./01-network-labs/04-packet-analysis-LAN-Web/)** | Analyse de paquets en réseau LAN et réseau Internet | 25/11/26 |
| **[Lab03](./01-network-labs/03-packet-analysis-NAT-local-distant/)** | Inspection et analyse de paquets dans un réseau local et distant | 24/11/26 |
| **[Lab02](./01-network-labs/02-DHCP-staticIP-config-packet-inspection/)** | Configuration DHCP et IPv4 statique ainsi qu'inspection de paquets | 23/11/26 |
| **[Lab01](./01-network-labs/01-basic-router-ip-config/)** | Configuration fondamentale de routeur et familiarisation avec le logiciel Cisco Packet Tracer | 22/11/26 |

### Cybersécurité 
#### LetsDefend
| Lab | Titre | Date |
| ----| ----- | ---- |
| **[Lab04](./02-security-labs/01-LetsDefend/04-Malicious-Macro-has-been-executed-SOC205/)**                 | Malicious Macro has been executed (SOC205) | 04/12/26 |
| **[Lab03](./02-security-labs/01-LetsDefend/03-VPN-Connection-Detected-from-Unauthorized-Country-SOC257/)**          | VPN connection detected from unauthorized country SOC257 | 02/12/26  |
| **[Lab02](./02-security-labs/01-LetsDefend/02-Ransomware-Detected-SOC145/)**          | Ransomware Detected (SOC145) | 01/12/26  |
| **[Lab01](./02-security-labs/01-LetsDefend/01-Exploitation-Detected-SOC335/)**          | Exploitation Detected (SOC335) | 30/11/26  |

---
## 3. Outils et Environnements utilisés
* **Simulation analyste SOC niveau 1** : https://app.letsdefend.io
* **Analyse réseau :** Wireshark (avec Npcap)
* **Simulation réseau :** Cisco Packet Tracer
* **Documentation & Versioning :** Visual Studio Code, Markdown, Git & GitHub
* **Virtualisation & Infrastructure :** Proxmov VE, Win11 Enterprise
    * Infrastructure Virtualisée 
        * Hyperviseur T1 : Proxmox VE 9.2.2
        * CPU : I7-7700K (4 coeurs / 8 threads avec Hyper-Threading @4,2 Ghz)
        * RAM : 16 Go DDR4 CL16 (3200 Mhz)
        * Stockage : 1 To SSD NVMe
    * Machines Virtuelles Principales (VM 100 et VM 101)
        * OS : Windows 11 Enterprise (64-bit)
        * vCPU : 4 vCPU 
        * RAM : 4 Go alloués
        * Stockage : 32 Go 
