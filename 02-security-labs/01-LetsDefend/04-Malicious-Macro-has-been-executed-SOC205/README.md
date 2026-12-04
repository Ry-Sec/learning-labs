# Lab04 : Malicious Macro has been executed (SOC205)
## 1. Informations Générales & Résumé
* **Date :** 04/12/2026
* **Outil / Alerte :** LetsDefend.io – Alerte SOC205 (EventID 231)
* **Verdict :** **True Positive – Exécution de malware confirmée (Macro Downloader)**

Suite à un email de phishing, l'utilisatrice Jayne (`172.16.17.198`) a extrait et ouvert un document Word piégé (`edit1-invoice.docm`), déclenchant l'exécution de PowerShell pour télécharger une charge utile depuis un serveur C2 (`greyhathacker.net`). Le poste a été isolé via l'EDR et l'email de phishing a été supprimé.

## 2. Fiche d'identité de l'alerte
* **Alert Name / Event ID :** `SOC205 - Malicious Macro has been executed / 231`
* **Date / Heure (UTC) :** `2024-02-28 05:42:02`
* **Source de détection :** `AV/EDR`
* **Actifs concernés :** `Hostname: Jayne` | `IP: 172.16.17.198` | `User: LetsDefend`
* **MITRE ATT&CK :** `T1566.001, T1059.001, T1059.003, T1204.002, T1071, T1105, T1571`
* **File Hash :** `1a819d18c9a9de4f81829c4cd55a17f767443c22f9b30ca953866827e5d96fb0`
* **File Name :** `edit1-invoice.docm`
* **File Path :** `C:\Users\LetsDefend\Downloads\edit1-invoice.docm`
* **IP Address :** `172.16.17.198`
* **AV/EDR Action :** `Detected`
* **Trigger Reason :** `Suspicious file detected on system.`
* **Verdict final :** `True Positive`
* **Temps de résolution de l'incident :** `27 mn`


## 3. Analyse envoyée sur LetsDefend (EN)
<table>
  <tr>
    <td width="40%">
      <img src="images/virustotal-edit1-invoice.docm.png" width="100%">
         <img src="Images/email-phishing-Jayne.png" width="100%">
        <img src="images/log-malware-Jayne.png" width="100%">
    </td>
    <td width="50%">

Verdict : True Positive
-  On 2024-02-28 at 06:12:23, user Jayne (`jayne@letsdefend.io`) received a phishing email from `jake.admin@cybercommunity.info` (Sender IP: `172.67.156.165`) with the subject "February Membership Fee". The email contained a password-protected ZIP attachment (`edit1-invoice.docm.zip`, password: "`infected`").
- The user extracted `edit1-invoice.docm` into the Downloads folder, and the AV/EDR detected it.
- VirusTotal confirmed that the file is a malicious macro downloader (31/65 detections).
- I checked the processes, terminal history, and network logs on Jayne's machine (`172.16.17.198`): the file was never opened/executed and there was no connection to the C2 server (***faux, voir le bilan***).
- Action taken: Isolated the host (Containment) because the file was not quarantined, and deleted the phishing email.

</td>
  </tr>
</table>

## 4. IoC 
* **SHA256 Hash :** `1a819d18c9a9de4f81829c4cd55a17f767443c22f9b30ca953866827e5d96fb0` *(Hash of the malicious file `edit1-invoice.docm`)*
* **Email Sender :** `jake.admin@cybercommunity.info` *(Sender address of the phishing email)*
* **IP Address (Sender) :** `172.67.156.165` *(IP address of the sending mail server)*

Trouvé ultérieurement (voir bilan) :
* **URL (C2) :** `http://www.greyhathacker.net/tools/messbox.exe` *(Accessed via `powershell.exe` HTTP GET – Proxy Action: Permit)*
* **IP Address (C2) :** `92.204.221.16` *(Destination IP of `www.greyhathacker.net`)*

## 5. Remédiations
* **Isolation** de l'hôte `Jayne` (`172.16.17.198`) via l'EDR.
* **Suppression** de l'email de phishing dans la boîte de `jayne@letsdefend.io`.
* **Escalade** au SOC N2 pour nettoyage du payload (`messbox.exe`)
* **Configurer l'EDR** pour qu'il mette automatiquement les fichiers suspects en quarantaine au lieu de simplement les détecter.
* **Désactiver les macros** par défaut sur les postes utilisateurs qui n'en ont pas besoin.
* **Prévenir l'utilisatrice** `Jayne` de ne pas ouvrir de pièces jointes chiffrées envoyées par des inconnus.

## 5. Bilan
![alt text](images/C2-access.png)  
En me fiant trop à l'absence d'informations dans Endpoint Security, j'ai raté le fait que le C2 a bien été contacté. Heureusement, l'hôte est isolé, mais ça aurait été grave dans de vraies conditions.

Dorénavant, je ferai *très* attention à croiser *toutes* les sources disponibles au lieu de me fier à une ou deux d'entre elles.