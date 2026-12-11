# Module 04 (Task 04): Enterprise Identity Infrastructure with Active Directory Domain Services (AD DS)

**Organization:** ITSimplera Solutions  
**Program:** System Administration & IT Infrastructure Services — Batch 02  
**Author:** Mmaduka Vincent Chukwuemeka (`ITSSA-B02-1023`)  
**Mentor:** Tahir Zaman  

## 📋 Lab Overview
End-to-end deployment of an **Active Directory Domain Services (AD DS)** forest (`itsimplera.local`) on **Windows Server 2019 (`SRV-1`)**, organizational unit and user/group lifecycle management, domain-joining a **Windows 10** workstation (`WIN10-CLIENT01`), and hands-on AD troubleshooting.

## 🛠️ Key Configurations & Diagnostics Completed
* **Static IPv4 & AD DS Role Installation (Tasks 4.1–4.2):** Assigned static IP `192.168.83.10` with self-pointing DNS and installed `AD-Domain-Services` with management tools via PowerShell.
* **Domain Controller Promotion (Task 4.3):** Promoted `SRV-1` to a new forest root (`itsimplera.local`, NetBIOS `ITSIMPLERA`) and verified `SYSVOL` and `NETLOGON` shares (`net share`) and AD-integrated DNS records (`dnsmgmt.msc`).
* **OU, User & Group Administration (Tasks 4.4–4.5):** Created the `IT-Department` OU, provisioned domain users (`j.doe`, `s.khan` → `s.ahmed`, `d.miller`), assigned membership in `IT-Support-Group`, and validated password resets and account disable/enable states.
* **Client Domain Join & Troubleshooting (Tasks 4.6–4.8):** Configured client DNS (`192.168.83.10`), joined `WIN10-CLIENT01` to `itsimplera.local`, confirmed Kerberos logon (`whoami`, `%logonserver%`), and resolved DNS resolution (`nslookup`) and account status troubleshooting scenarios.

## 📄 Full Technical Report
👉 [View Complete PDF Report](./ITSSA_BA02_TASK04_VINCENT_1023.pdf)
