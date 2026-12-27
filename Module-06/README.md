# Module 06 (Task 06): Enterprise Virtualization with VMware ESXi 8.0

**Organization:** ITSimplera Solutions  
**Program:** System Administration & IT Infrastructure Services — Batch 02  
**Intern:** Mmaduka Vincent Chukwuemeka (`ITSSA-B02-1023`)  
**Mentor:** Tahir Zaman  

## Lab Summary
In this lab, I deployed a nested **VMware ESXi 8.0.3** Type-1 hypervisor (`esxi-01.itsimplera.local`), configured static management networking and NTP synchronization, provisioned VMFS 6 datastore storage, and deployed and snapshotted a nested Linux guest VM (`SRV-APP-01`).

## What I Built & Verified
* **Hypervisor Deployment & DCUI Setup (Tasks 6.1–6.2):** Installed VMware ESXi 8.0.3 with nested hardware virtualization enabled, configured static IPv4 (`192.168.83.50/24`), gateway (`192.168.83.2`), and DNS via DCUI, and validated network reachability.
* **Host Client Web UI & NTP Synchronization (Task 6.3):** Accessed the ESXi HTML5 Host Client (`https://192.168.83.50`) and configured `ntpd` (`pool.ntp.org`, `216.239.35.0`) with automatic startup policy.
* **Virtual Networking & VMFS 6 Storage (Task 6.4):** Verified `vSwitch0` (`vmk0` and `VM Network` bound to `vmnic0`), formatted a 20 GB SATA disk as `datastore1` (VMFS 6), and uploaded `alpine-standard-3.25.1-x86_64.iso` into `ISO-Images`.
* **Nested Guest Provisioning & Snapshot Management (Tasks 6.5–6.6):** Built `SRV-APP-01` (`1 vCPU`, `768 MB RAM`, `10 GB` thin-provisioned disk), verified `eth0` network connectivity (`192.168.83.60`), and captured the `Baseline-Clean-Install` snapshot.

## Full Technical Report
👉 [View Complete PDF Report](./ITSSA_BA02_TASK06_VINCENT_1023.pdf)
