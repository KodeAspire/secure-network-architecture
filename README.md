# Northbridge Savings & Finance: Security Review & Layered Defense Architecture

## 📌 Project Overview
This repository contains a comprehensive security assessment, threat model, and network hardening plan for a simulated mid-sized financial services provider ("Northbridge Savings & Finance"). The objective was to design a layered security architecture to protect customer financial data, mitigate rising ransomware threats, and secure a new third-party payment integration.

This project was completed as a collaborative effort by a team of four as part of the BSc. Hons. Information Technology specializing in Cybersecurity degree program at SLIIT.

## 🛡️ My Individual Contributions
My specific technical contributions included:

* **Threat Modeling (Section 3):** Authored detailed threat models for Physical Security (T3 - Server Room & Branch Access) and Third-Party Integration (T4 - Payment Processor Compromise).
* **Security Architecture (Section 4):** Designed the master Control-to-Threat mapping, the Function × Category (NIST-style) matrices, and the Control Minimization justification.
* **Technology Justification (Section 5.4):** Evaluated and drafted the final comparative justification for the Hybrid IDS/IPS selection.
* **Practical Implementation (Section 6.2):** Configured and verified Layer 2 Port Security and Storm Control in Cisco Packet Tracer to mitigate rogue device and physical access threats.

## 🏗️ Architecture & Frameworks Used
* **Threat Modeling:** Asset → Vulnerability → Threat → Exploit → Attack → Impact → Risk chain.
* **Controls:** Aligned with NIST SP 800-53 categories (Preventive, Detective, Deterrent, Corrective, Recovery, Compensating).
* **Network Hardening:** Cisco IOS CLI configurations (Packet Tracer).

## 📂 Repository Contents
* `Network_Security_Review_Northbridge.pdf` - The complete, compiled portfolio report containing the executive summary, threat models, architecture, and Packet Tracer screenshots.
* `README.md` - Project overview and contribution summary.

## 👥 Group Attribution
This was a team effort. While this repository highlights my individual contributions, the full report includes excellent work from my teammates, including:
* VPN and AAA technology evaluations.
* Additional Packet Tracer configurations (VLAN segmentation, DHCP Snooping, NTP/SSH Hardening, and ACL isolation).

*Disclaimer: "Northbridge Savings & Finance" is a fictional company created for this academic scenario. All network designs and configurations were performed in a simulated Cisco Packet Tracer environment.*
