# Lab02 : Ransomware Detected (SOC145)
## 1. Informations Générales
* **Date** : 01/12/2026
* **Outil** : 
    * LetsDefend.io alerte SOC145
* **Objectifs** : 
    * [Monitoring](#21-monitoring)
    * [Scoping](#22-scoping)
    * [Qualification et décision](#23-qualification-et-décision)
    * [Reporting](#24-reporting)
    * [Bilan](#3-bilan)

## 2. Étapes
### 2.1. Monitoring

<table>
  <tr>
    <td width="40%">
      <img src="images/alert-soc145.png" width="100%">
    </td>
    <td width="50%">

Prise en charge de l'alerte critique SOC145 : détection de ransomware autorisé à partir d'un programme `ab.exe` (hash : `0b486fe0503524cfe4726a4022fa6a68`) le 23/05/2021 sur le PC MarkPRD `172.16.17.88`

</td>
  </tr>
</table>

### 2.2. Scoping
#### 2.2.1 Externe
<table>
  <tr>
    <td width="40%">
      <img src="images/virustotal-alert.png" width="100%">
    </td>
    <td width="50%">

Le fichier ab.exe, hash `0b486fe0503524cfe4726a4022fa6a68`, est détecté comme ransomware par 61 antivirus. 

</td>
  </tr>
</table>

#### 2.2.2 Interne
<table>
  <tr>
    <td width="40%">
      <img src="images/endpoint-MarkPRD.png" width="100%">
      <img src="images/ab-process.png" width="100%">
    </td>
    <td width="50%" style="text-align: justify;">

Dans Endpoint security, on confine immédiatement le PC. On voit également que le processus est actif.

</td>
  </tr>
</table>

<table>
  <tr>
    <td width="40%">
      <img src="images/trojan-MarkPRD.png" width="100%">
      <img src="images/virustotal-trojan.png" width="100%">
      <img src="images/url-malware-virustotal.png" width="100%">
    </td>
    <td width="50%" style="text-align: justify;">

Dans Log Mangement, on voit également un trojan `BAL_GB9684140238GE.doc`(hash : `ac596d282e2f9b1501d66fce5a451f00`) accédant à une page web `http://thuening.de/cgi-bin/uo9wm/` à l'adresse `81.169.145.105`, détecté comme malware par Virustotal . Ainsi qu'une requête suspicieuse le 02/02/2021 d'une page web `http://nuangaybantiep.xyz`.

</td>
  </tr>
</table>

### 2.3. Qualification et décision
Artefacts :
* file hash `0b486fe0503524cfe4726a4022fa6a68` du ransomware ab.exe, le 23/05/2021
* file hash `ac596d282e2f9b1501d66fce5a451f00` du trojan `BAL_GB9684140238GE.doc`, le 29/08/2020.
* ip adress : `81.169.145.105` page web malware `http://thuening.de/cgi-bin/uo9wm/` contacté depuis le trojan `BAL_GB9684140238GE.doc`.
* url : `http://nuangaybantiep.xyz` requête de page web suspicieuse le 02/02/2021.

### 2.4. Reporting
**Verdict : vrai positif, pc confiné.**

Sur 172.16.17.88 (MarkPRD) : ransomware `ab.exe` (hash : `0b486fe0503524cfe4726a4022fa6a68`), action permise, le 28/08/2020. Trojan `BAL_GB9684140238GE.doc` (hash `ac596d282e2f9b1501d66fce5a451f00`) contacte page web malware `http://thuening.de/cgi-bin/uo9wm/`, ip : `81.169.145.105`. Et requête de page web suspicieuse `http://nuangaybantiep.xyz` le 02/02/2021. 

### 3. Bilan
Alerte réalisée en 30 minutes. Cet exercice m'a permis de me familiariser avec le regroupement d'informations pertinentes de plusieurs anomalies sur un même périphérique. Le trojan montre l'importance de sensibiliser les employés à ne pas cliquer sur des documents inconnus.

Quelques hésitations sur la manière de hiérarchiser les preuves et de synthétiser clairement le rapport final. Absence de formation précise à ce niveau pour le moment.

