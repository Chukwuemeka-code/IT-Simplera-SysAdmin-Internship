# Module 05 (Task 05): Core Enterprise Infrastructure Services — DNS, DHCP, SMB & Group Policy

**Organization:** ITSimplera Solutions  
**Program:** System Administration & IT Infrastructure Services — Batch 02  
**Intern:** Mmaduka Vincent Chukwuemeka (`ITSSA-B02-1023`)  
**Mentor:** Tahir Zaman  

## Lab Summary
In this lab, I expanded our Windows Server 2019 Domain Controller (`SRV-1` / `itsimplera.local`) into a full enterprise infrastructure hub and tested every service end-to-end on domain-joined Windows 10 clients (`WIN10-CLIENT01` and `WIN10-CLIENT02`).

## What I Built & Verified
* **Network & Time Sync (Task 5.1):** Confirmed static IPv4 (`192.168.83.10`) and active Windows Time (`w32time`) synchronization across the domain.
* **DNS Zone Administration (Task 5.2):** Created an AD-integrated IPv4 Reverse Lookup Zone (`83.168.192.in-addr.arpa`), added `A`, `CNAME` (`portal`), and `PTR` records, configured external forwarder `8.8.8.8`, and verified forward/reverse lookups using `nslookup`.
* **Windows Server DHCP (Tasks 5.3–5.4):** Disabled VMware NAT DHCP to prevent conflicts, installed and authorized the DHCP role on `SRV-1`, configured scope `192.168.83.0/24` (exclusions `.1–.20`, options `003`, `006`, `015`), bound a MAC reservation (`192.168.83.50`) for `WIN10-CLIENT02`, and verified client leases.
* **SMB File Sharing & Drive Mapping (Task 5.5):** Created `C:\IT-Shared` with combined Share and NTFS `Modify` permissions, then mapped persistent drive `Z:` on `WIN10-CLIENT01` under domain user `ITSIMPLERA\j.doe`.
* **Group Policy & Troubleshooting (Tasks 5.6–5.7):** Linked `GPO-IT-Workstation-Baseline` to the `IT-Department` OU, enforced a pre-logon security banner and Control Panel restriction, verified delivery via `gpupdate /force` and `gpresult /r`, and diagnosed external vs. internal DNS resolution issues.

## Full Technical Report
👉 [View Complete PDF Report](./ITSSA_BA02_TASK05_VINCENT_1023.pdf)
