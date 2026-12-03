# Module 03 (Phase 02 — Module 01): Windows Server 2019 Provisioning, Configuration & Troubleshooting

**Organization:** IT Simplera Solution  
**Program:** System Administration & IT Infrastructure Services — Batch 02  
**Author:** Mmaduka Vincent Chukwuemeka (`ITSSA-B02-1023`)  
**Mentor:** Tahir Zaman  

## 📋 Lab Overview
End-to-end deployment, post-installation baseline configuration, administrative interface customization, BitLocker feature installation, and layered server troubleshooting on a virtualized **Windows Server 2019 Standard Evaluation (Desktop Experience)** host (`SRV-01`) paired with a Windows 10 management client (`WIN10-CLIENT01`).

## 🛠️ Key Configurations & Diagnostics Completed
* **Server Provisioning (`SRV-01`):** Installed Windows Server 2019 (Desktop Experience), renamed the host to `SRV-01`, and verified OS and hardware baselines.
* **Initial Baseline & Licensing:** Synchronized regional time (`(UTC+04:00) Abu Dhabi, Muscat`), enabled Remote Desktop with Network Level Authentication (NLA), checked Windows Update catalog status, and verified evaluation activation (`slmgr /xpr`).
* **Administrative Customization:** Applied a custom server desktop background and pinned core management tools (`Server Manager`, `Command Prompt`, `PowerShell ISE`, `Event Viewer`) to the Start Menu.
* **Server Diagnostics & Security:** Verified `Windows Audio` default service posture (`Manual` / `Stopped` in `services.msc`), installed BitLocker Drive Encryption (`Install-WindowsFeature BitLocker`) and verified post-reboot state (`Get-WindowsFeature BitLocker`), executed layered network diagnostics (`ipconfig /all`, `ping`, `tracert`, `nslookup`), validated cross-VM RDP connectivity, and investigated System Warning logs (`Event ID 1076` in `eventvwr.msc`).

## 📄 Full Technical Report
👉 [View Complete PDF Report](./ITSSA_BA02_TASK03_MMADUKA_1023.pdf)
