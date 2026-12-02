# Lab03 : VPN Connection Detected from Unauthorized Country (SOC257)
## 1. Informations Générales
* **Date :** 02/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC257
* **Objectifs :** [Monitoring](#21-monitoring), [Scoping](#22-scoping), [Qualification et décision](#23-qualification-et-décision), [Reporting](#24-reporting) et [Bilan](#3-bilan).

## 2. Étapes
### 2.1. Monitoring

<table>
  <tr>
    <td width="40%">
      <img src="images/alerte-SOC257.png" width="100%">
    </td>
    <td width="50%">

Le 13/02/2024 à 02:04:00, une connection VPN d'un pays non autorisé est détecté. 

</td>
  </tr>
</table>

### 2.2. Scoping
#### 2.2.1 Externe

<table>
  <tr>
    <td width="40%">
      <img src="images/source-ip-virustotal.png" width="100%">
    </td>
    <td width="50%">

Source IP `113.161.158.12` malveillante (Vietnam)

</td>
  </tr>
</table>

#### 2.2.2. Interne
<table>
  <tr>
    <td width="40%">
      <img src="images/log-OTP.png" width="100%">
      <img src="images/email-OTP.png" width="100%">
    </td>
    <td width="50%">

Attaque brute-force, 3 tentatives avec les identifiants de `monica@letsdefend.io`. Accès bloqué. Code OTP généré et envoyer à l'adresse email de l'utilisateur pour se connecter. 

</td>
  </tr>
</table>

### 2.3. Qualification et décision

True positive. Attaque brute-force contre le VPN de l'entreprise à partir des identifiants compromis de `monica@letsdefend.io`. 

Artefacts :
* `113.161.158.12` | Adresse IP de l’attaqueur, source de de l'attaque par brute-force (Vietnam)
* `https://vpn-letsdefend.io` | VPN ciblé

### 2.4. Reporting

True Positive. Brute-force login attempts from 113.161.158.12 (Vietnam) against the VPN portal using the compromised credentials for `monica@letsdefend.io`. Attack blocked by MFA (OTP verification failed), no unauthorized access occurred. Recommended resetting the user's password and blocking the source IP on the firewall.

## 3. Bilan
Clôture de l'alerte en 23 minutes. Cet incident montre l'importance de la double authentification pour une protection contre des identifiants compromis.

