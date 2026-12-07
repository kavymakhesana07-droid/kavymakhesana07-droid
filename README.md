# 👋 Hi, I'm Kavy Makhesana

**3rd Year B.Tech Cyber Security Student** | **CCST Networking Certified** | **ISC2 Candidate**  
**Network Security Engineer Aspirant** | **Ethical Hacker** | **CTF Player**

📍 Vadodara, Gujarat, India | 📧 kavymakhesana07@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/kavy-makhesana-77598a328/) | 🎯 [TryHackMe](https://tryhackme.com/p/KavyMakhesana) | 🌐 [Portfolio](https://kavymakhesana07-droid.github.io/)

---

## 🎯 Career Objective

Detail-oriented Network Security Engineer with **Cisco CCST Networking certification** and hands-on experience in **network troubleshooting, security operations, and Python automation**. Seeking an entry-level **Network Administrator / Network Engineer / SOC Analyst** role where I can apply my expertise in LAN/WAN, TCP/IP, DNS, DHCP, VPN, firewalls, and threat modeling to secure and optimize enterprise infrastructure.

---

## 🏆 Certifications

| Certification | Issuer | Date | Status |
|---------------|--------|------|--------|
| **Cisco Certified Support Technician (CCST) - Networking** | Cisco | Jan 2026 | ✅ **Certified** |
| **ISC2 Candidate - Certified in Cybersecurity (CC)** | ISC2 | Mar 2026 – Mar 2027 | 🔄 **Active Candidate** |
| **Cryptography and Network Security** (12-week, 61%) | NPTEL, IIT Kharagpur | May 2026 | ✅ **Completed** |
| **AWS Academy Graduate - Cloud Foundations** (20 hrs) | Amazon Web Services | Jul 2026 | ✅ **Completed** |
| **Complete Ethical Hacking Masterclass** (130 hrs) | Udemy | Jul 2026 | ✅ **Completed** |
| **STRIDE: Threat Modeling Step by Step** | Udemy | Feb 2026 | ✅ **Completed** |
| **Introduction to Programming Using Python** | IBM | Sep 2025 | ✅ **Completed** |
| **JavaScript** | Information Technology Specialists | Apr 2025 | ✅ **Completed** |
| **Introduction to Modern AI** | Cisco Networking Academy | Apr 2025 | ✅ **Completed** |
| **Ethical Hacker** | Cisco Networking Academy | Apr 2025 | ✅ **Completed** |
| **Networking Basics** | Cisco Networking Academy | Sep 2026 | ✅ **Completed** |
| [**Network Defense**](https://www.credly.com/badges/b3dac8f2-3412-4f19-836d-e25083cd8226) | Cisco Networking Academy | Dec 2026 | ✅ **Completed** |

---

## 🛠️ Technical Skills

### 🌐 Networking & Infrastructure
`LAN/WAN` `TCP/IP` `DNS` `DHCP` `VPN` `Routers & Switches` `Firewalls` `Network Configuration` `Troubleshooting` `Network Fundamentals` `BGP` `OSPF` `VLAN` `Subnetting`

### 🖥️ Systems & IT Support
`Windows Server` `Active Directory` `Linux (Ubuntu/CentOS/Kali)` `IT Support & Helpdesk` `Technical Documentation` `Ticketing Systems` `System Administration`

### 🔐 Security & Ethical Hacking
`Network Security` `Cryptography` `Vulnerability Assessment` `Threat Modeling (STRIDE)` `Ethical Hacking` `Capture The Flag (CTF)` `Phishing Analysis` `Digital Forensics` `Malware Analysis` `SIEM` `Incident Response`

### ☁️ Cloud & Programming
`AWS Cloud Foundations` `Python` `JavaScript` `Data Science` `Data Analytics` `Bash/PowerShell` `Git/GitHub` `Docker` `Kubernetes (k3d)` `Kafka/Redpanda`

### 🛠️ Tools & Platforms
`Wireshark` `Nmap` `Burp Suite` `Metasploit` `Scapy` `Zeek` `Suricata` `Elasticsearch` `Grafana` `Prometheus` `MLflow` `Jupyter` `VS Code`

---

## 🚀 Featured Projects

### 🛡️ **NetSentinel — Autonomous NOC/SOC Command Center** ✅ **v1.0.0 Released · CI Passing**
> **Unified Network Incident Triage, STRIDE Threat Modeling, Cryptography Audit & Forensic Kill-Chain Command Center**  
> **Tech:** Python, FastAPI, NetworkX, Pydantic, STRIDE, MITRE ATT&CK, Cisco IOS, AWS Security Groups, Typer & Rich, GitHub Actions  
> **NOC Triage & Path Simulator:** Simulates L2–L7 packet traversal across 802.1Q trunks, IPsec VPNs, Cisco IOS ACLs, and AWS SGs; diagnoses OSI L1–L7 root causes (VLAN pruning, ACL blocks, DHCP exhaustion/rogue DHCP, DNS poisoning) and verifies auto-remediation on cloned topologies  
> **STRIDE & Crypto Audit:** Detects plaintext protocols (`Telnet`, `SNMPv2c`, `SMBv1`), deprecated crypto (`TLS 1.0/1.1`, `3DES`, `MD5`, `DH2`), Cisco IOS hardening gaps, `0.0.0.0/0` AWS SG rules, and graph articulation-point Single Points of Failure  
> **SOC Forensics:** Inspects phishing headers (SPF/DKIM/DMARC, Reply-To spoofing, lookalike URLs) and correlates DNS, C2 beacons, and lateral SMB events into MITRE ATT&CK kill chains with interactive Web UI, CLI, and Markdown executive reports  
> **Repo:** [github.com/kavymakhesana07-droid/netsentinel-noc-soc](https://github.com/kavymakhesana07-droid/netsentinel-noc-soc)

### 🌐 **Enterprise Campus Network Lab** 🔧 **Configs validated · Packet Tracer testing in progress**
> **Two-site enterprise network (HQ campus + branch) in Cisco IOS: segmentation, routing, secure branch connectivity and hardening**  
> **Tech:** Cisco IOS, Packet Tracer, Python, GitHub Actions  
> **Design:** 802.1Q VLANs (Faculty, Students, IT-Admin, Servers, Mgmt) → Rapid-PVST+ + LACP → Layer 3 core with inter-VLAN routing and per-VLAN ACLs → OSPF to the edge router → PAT + IPsec site-to-site VPN to the branch  
> **Security:** SSH-only management restricted to the IT-Admin subnet, port security, DHCP snooping, BPDU guard, NAT exemption for VPN traffic  
> **Validation:** Python script runs 112 consistency checks across 7 device configs in CI; build guide, verification checklist and 7 break/fix troubleshooting scenarios included  
> **Repo:** [github.com/kavymakhesana07-droid/enterprise-campus-network-lab](https://github.com/kavymakhesana07-droid/enterprise-campus-network-lab)

### 🔥 **AI Network Anomaly Detection System** ✅ **v0.2.0 Released (Complete)**
> **Production-grade hybrid ML anomaly detection for network traffic**  
> **Tech:** Python, PyTorch, Kafka/Redpanda, Kubernetes, ONNX, Redis, Grafana  
> **Architecture:** Pluggable ingestors (PCAP, Live, NetFlow, Zeek, Cloud) → Unified feature extraction → Tiered detection (Fast Path: Isolation Forest + ONNX Runtime <10ms | Deep Path: LSTM-AE + XGBoost + GNN) → Alert correlation → Multi-output (SIEM, Dashboard, ChatOps)  
> **ML Approach:** Hybrid unsupervised pre-training (LSTM Autoencoder on normal traffic) + supervised fine-tuning (XGBoost on CICIDS/UNSW-NB15)  
> **Deployment:** k3d local K8s + Docker Compose + GitHub Actions CI/CD + GitOps (ArgoCD)  
> **Repo:** [github.com/kavymakhesana07-droid/ai-network-anomaly-detection](https://github.com/kavymakhesana07-droid/ai-network-anomaly-detection)  
> **Release:** [v0.2.0](https://github.com/kavymakhesana07-droid/ai-network-anomaly-detection/releases/tag/v0.2.0)

### 🧠 **CWM-Sci — Causal World Model for Scientific Discovery** ✅ **v0.1.0 Released**
> **Foundation model that learns causal laws (not just correlations) from scientific data**  
> **Tech:** Python, Datalog, PyTorch, FastAPI  
> **Architecture:** Causal discovery → Do-calculus engine → Counterfactual planner → Execution engine  
> **Key Innovation:** Learns causal laws with formal do-calculus proofs — answers "what causes Y?" not just "what correlates with Y?"  
> **Repo:** [github.com/kavymakhesana07-droid/cwm-sci](https://github.com/kavymakhesana07-droid/cwm-sci)  
> **Release:** [v0.1.0](https://github.com/kavymakhesana07-droid/cwm-sci/releases/tag/v0.1.0)

### 🛡️ **Cyber Security Operations Simulation** (Datacom via Forage)
> Diagnosed simulated network/connectivity tickets (LAN/WAN, DNS, DHCP, VPN) using structured IT support methodology. Documented technical resolutions and best practices.

### 🔍 **Cybersecurity Analyst Simulation** (Tata Group via Forage)
> Evaluated network/system vulnerabilities in RFP review process. Assessed encryption standards and security controls. Compiled technical risk assessment report.

### 🎯 **Phishing Investigation & Malware Forensics** (Deloitte via Forage)
> Investigated simulated phishing incident (email analysis, social engineering flags). Reviewed digital forensic evidence for malware attack trace. Communicated findings to non-technical stakeholders.

### 📊 **Data Analytics & AI** (Deloitte via Forage)
> Analyzed business datasets using Python for trends/insights. Built forecasting/classification ML models. Created data visualizations and stakeholder presentations.

### 🏁 **Breach Havoc CTF** (The Hackers Meetup, Parul University)
> Participated in Capture The Flag competition — web exploitation, network forensics, cryptography, reverse engineering.

---

## 🎓 Education

| Degree | Institution | Period | Score |
|--------|-------------|--------|-------|
| **B.Tech Cyber Security** | Parul University, Vadodara | 2024 – 2028 | Pursuing |
| **Higher Secondary (12th), Science** | P.P. Savani Chaitanya Vidhya Sankul, Surat | 2023 – 2024 | 63% |
| **Secondary (10th)** | P.P. Savani Vidhya Bhavan, Surat | 2021 – 2022 | 83% |

---

## 🏅 Additional Training & Platforms

- **TryHackMe:** Linux Fundamentals, Careers in Cyber, Defensive Security Intro, Offensive Security Intro — [tryhackme.com/p/KavyMakhesana](https://tryhackme.com/p/KavyMakhesana)
- **Continuous Learning:** Active on TryHackMe, HackTheBox, CTFtime; weekly labs and writeups

---

## 💡 What I Bring

- **Networking Foundation:** CCST certified — deep understanding of L2/L3 protocols, routing, switching, firewalls
- **Security Mindset:** 130hr ethical hacking masterclass + CTF experience + threat modeling (STRIDE)
- **Automation Skills:** Python for network automation, log analysis, tooling, ML pipelines
- **Production Engineering:** Docker, K8s, CI/CD, monitoring, GitOps — not just scripts, but deployable systems
- **Communication:** Technical documentation, stakeholder reporting (Deloitte simulations), cross-team collaboration
- **Growth Mindset:** ISC2 Candidate, continuous certifications, hands-on labs daily

---

## 🌐 Live Portfolio

**[Visit my portfolio website →](https://kavymakhesana07-droid.github.io/)**

Full breakdown of projects, architecture diagrams, skills matrix, and contact details.

---

---

*"Security is not a product, it's a process. I build processes that scale."*
