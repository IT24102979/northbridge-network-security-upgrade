# northbridge-network-security-upgrade
Network Security upgrade project using threat modeling, centralized logging, NTP and Site-to-Site IPsec VPN.

# 🔐 Northbridge Savings & Finance: Network Security Upgrade Project

This repository documents a comprehensive network security review and upgrade project for a mid-sized regional financial institution, completed as part of the Network Security module. 

## 📌 Project Overview
Northbridge Savings & Finance historically relied on physical security but lacked modern IT security controls. The network suffered from a flat architecture, shared VPN accounts, no Multi-Factor Authentication (MFA), and no centralized monitoring. Following recent ransomware threats in the region and a social engineering attempt, the CTO commissioned a full security review to secure the network before a new third-party payment integration goes live.

Our team delivered a unified security upgrade plan, including threat modeling, a layered security plan, multi-vendor technology evaluations, and hands-on network hardening configurations.

## 👥 Team Members
- K.R.D.A.P.M. Rajapaksha
- N.D.K.P. Jayasooriya
- J.M.M.N. Jayasundara
- **N.T.S. De Silva** 

## 👤 My Individual Contributions (N.T.S. De Silva)
While this was a collaborative group effort, my specific responsibilities included:

### 1. Threat Modeling
I identified and modeled two high-risk scenarios using the asset → vulnerability → threat → exploit → attack → impact → risk framework:
- **Threat 7:** Exploitation of Outdated/Unpatched Branch Systems (Risk Score: 8/10)
- **Threat 8:** Lack of Centralized Logging and Monitoring (Risk Score: 7.5/10)

### 2. Technology Proposal & Comparative Evaluation
I independently researched and proposed a **Juniper-based security stack** (SRX Series Firewalls, Mist Access Assurance for AAA, and integrated SRX IPS). I then participated in a rigorous head-to-head group evaluation, comparing my Juniper proposal against Cisco, Fortinet, and Palo Alto alternatives to select the best final architecture for the bank.

### 3. Network Hardening Configurations (Cisco Packet Tracer)
I designed and verified two critical network security configurations:
- **Configuration 3: Centralized Syslog + NTP Logging:** Configured network devices to synchronize time and forward logs to a central head-office server, establishing a foundational audit trail.
- **Configuration 4: Site-to-Site IPsec VPN:** Built and verified an encrypted IPsec tunnel between the Head Office and Branch 1, securing WAN traffic for banking operations.

## 🛠️ Technologies & Tools
- Cisco Packet Tracer (CLI Configuration & Verification)
- Threat Modeling Frameworks (Asset to Risk Chain)
- IPsec VPN, Syslog, NTP, VLANs, ACLs
- Multi-vendor Security Architecture Analysis (Cisco, Juniper, Fortinet, Palo Alto)

## 📂 Repository Structure
- `/threat-modeling/`: Individual threat modeling documentation.
- `/technology-recommendations/`: My independent Juniper solution analysis and group evaluation.
- `/packet-tracer/`: configuration scripts and verification details for my two assigned hardening tasks.

