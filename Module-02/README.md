# Module 02: Windows Client Administration, Local Security Policies, RDP & Firewall Hardening

**Organization:** IT Simplera Solution  
**Program:** System Administration & IT Infrastructure Services — Phase 01 (Task 02)  
**Author:** Mmaduka Vincent Chukwuemeka (Batch-02)  
**Mentor:** Tahir Zaman  

## Lab Overview
End-to-end Windows 10 workstation security hardening, role-based access control, secure remote administration, stateful host firewall engineering, and security event auditing across a two-node virtualized topology (`WIN10-CLIENT01` and `WIN10-CLIENT02`).

## Key Configurations Implemented
* **Local User & Group Governance (`lusrmgr.msc` / CLI):** Provisioned standard accounts (`emp.user1`, `emp.user2`) under the Principle of Least Privilege and restricted Remote Desktop access exclusively to `emp.user1`.
* **Local Security Policy Hardening (`secpol.msc`):** Enforced password complexity, 10-character minimum length, 5-password history, a 3-attempt account lockout threshold (15-minute duration), and a pre-logon legal notice banner.
* **Secure Remote Desktop (`mstsc` + NLA):** Enabled Network Level Authentication and verified authorized session establishment alongside unauthorized logon rejection.
* **Windows Defender Firewall (`wf.msc`):** Configured IP-scoped inbound rules for RDP (`TCP 3389`) and ICMPv4 Echo Requests, created a custom inbound block rule for Telnet (`TCP 23`), and verified traffic behavior via PowerShell `Test-NetConnection`.
* **Security & RDP Log Auditing (`eventvwr.msc`):** Audited authentication and RDP telemetry across Security (`Event ID 4624`) and TerminalServices RemoteConnectionManager operational logs (`Event ID 261`, `1149`).

## Real-World Troubleshooting Highlights
* **Cloned VM DHCP Conflict Resolution:** Identified duplicate IPv4 lease behavior after linked cloning and resolved it via `ipconfig /release` and `ipconfig /renew`.
* **RDP Credential Cache Isolation:** Cleared saved Windows Credential Manager entries (`TERMSRV`) to accurately test role-based RDP denial for standard user `emp.user2`.
* **Dynamic Firewall Rule Scoping:** Realigned inbound firewall rules and verified port-level enforcement using `Test-NetConnection`.

## Full Lab Report
👉 [View Complete PDF Report](./Mmaduka_Vincent_Chukwuemeka_Module02_Report.pdf)
