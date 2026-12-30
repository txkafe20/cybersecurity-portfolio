# Cybersecurity & Network Security Lab Portfolio

Welcome to my cybersecurity lab portfolio. This repository documents hands-on labs I completed in virtualized environments and network simulators to practice core skills for an **Entry-Level Cybersecurity Analyst** role.

All sensitive information, private IP addresses where appropriate, and confidential course materials have been removed or sanitized. Lab write-ups focus on what I built, why each security control matters, and how I verified the results.

---

## 📁 Repository Structure

| Folder | Focus Area | Key Tools & Technologies |
| :--- | :--- | :--- |
| [`01-active-directory-home-lab/`](./01-active-directory-home-lab/) | Identity & Access Management / SysAdmin | VirtualBox, Windows Server 2019, Windows 10, PowerShell |
| [`02-network-security-packet-tracer/`](./02-network-security-packet-tracer/) | Network Security & Monitoring | Cisco Packet Tracer, NetFlow, Syslog, AAA, Zone-Based Firewalls, IPv6 ACLs |
| [`03-snort-ids-firewall-rules/`](./03-snort-ids-firewall-rules/) | Intrusion Detection & Incident Response | Snort, `iptables`, `tcpdump`, Mininet / Linux VM |

---

## 🧪 Featured Labs

### 1. [Active Directory Home Lab](./01-active-directory-home-lab/README.md)
Built a virtualized Windows domain environment using Oracle VirtualBox, a Windows Server 2019 Domain Controller, and a Windows 10 client machine. Used PowerShell scripts to automate bulk user provisioning and practiced verifying domain connectivity and organizational unit (OU) structure.

### 2. [Enterprise Network Security & Monitoring](./02-network-security-packet-tracer/README.md)
Configured network monitoring, centralized logging, authentication controls, and firewall rules in Cisco Packet Tracer. Implemented NetFlow for traffic visibility, Syslog for centralized log collection, AAA accounting, Zone-Based Policy Firewalls (ZPF), and IPv6 Access Control Lists (ACLs).

### 3. [Snort IDS & Firewall Rules](./03-snort-ids-firewall-rules/README.md)
Used Snort Intrusion Detection System (IDS) on a Linux lab topology to monitor network traffic, trigger alerts on simulated malicious downloads, capture packet data with `tcpdump`, and write an `iptables` firewall rule to block the malicious server traffic.

---

## 🖼️ How to Add Your Screenshots
Each lab folder contains a `screenshots/` subfolder with a `README.md` checklist explaining which images to capture and what to name them. Once you upload your `.png` images into the corresponding `screenshots/` folder, GitHub will automatically display them in each lab write-up.

---

## ⚠️ Disclaimer
All labs documented in this repository were performed strictly in isolated home labs, virtual machines, or network simulation environments for educational purposes.
