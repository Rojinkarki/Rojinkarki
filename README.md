<p align="center">
  <img src="./profile.png" width="150" alt="Rojin Karki" />
</p>

<h1 align="center">Rojin Karki</h1>

<p align="center">
  <b>Aspiring Security Engineer · Detection & Identity Security · Network Defense</b><br/>
  Computer Science (Cybersecurity) @ De Anza College · Sunnyvale, CA
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rojinkarki/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://rojinkarki.com.np"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:karkirojin999@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

I build and defend enterprise-style environments (Active Directory, SIEM pipelines, segmented networks) and write the Python tooling around them.

🔎 **Open to:** Cybersecurity, SOC, and Security Engineering internships  
🛠️ **Currently:** Building Sentinel Graph AI and expanding my AEGIS detection lab

<table align="center">
  <tr>
    <td align="center"><b>1,600+</b><br/><sub>users supported<br/>on Active Directory</sub></td>
    <td align="center"><b>250+</b><br/><sub>bank branches<br/>supported</sub></td>
    <td align="center"><b>1,000+</b><br/><sub>Windows endpoints<br/>deployed</sub></td>
    <td align="center"><b>500+</b><br/><sub>AD accounts<br/>managed</sub></td>
  </tr>
</table>

---

## 🚀 Featured Projects

### 🛡️ AEGIS Enterprise Cybersecurity Home Lab

An isolated enterprise-style lab for hands-on practice with identity management, endpoint monitoring, firewalling, and threat detection, built entirely in VirtualBox.

**What I built**
- Windows Server 2025 domain controller (`corp.aegis.test`) with Active Directory Domain Services, DNS, Organizational Units, privileged user management, and Group Policy security baselines
- Windows 11 domain workstation with Sysmon logging, running on an internal network (`10.50.0.0/24`)
- Splunk Enterprise, Wazuh SIEM, and Suricata IDS, with OPNsense for firewalling and segmentation
- Detection rules that I tested and validated against failed logins, account changes, and encoded PowerShell execution

**Skills demonstrated:** identity security, log collection and correlation, detection engineering, alert validation

`Active Directory` `Windows Server 2025` `Splunk` `Wazuh` `Sysmon` `OPNsense` `Suricata` `VirtualBox`

<!-- Add your repo link: **[View Repository →](https://github.com/Rojinkarki/YOUR-REPO)** -->

---

### 🧠 Sentinel Graph AI

A security investigation platform that maps the relationships between user identities, assets, permissions, and security events, so analysts can connect isolated alerts instead of reading them one by one.

**What I built**
- Modular FastAPI backend with PostgreSQL storage and Alembic database migrations
- React dashboard that lets technical and non-technical users trace security risks visually
- Authentication and authorization, secure configuration management, and a REST API layer
- Docker containers for each service, plus GitHub Actions workflows that automate testing, linting, and migration checks
- Azure deployment architecture for the cloud-hosted version

**Skills demonstrated:** full-stack development, API design, security data modeling, CI/CD, cloud deployment

`Python` `FastAPI` `PostgreSQL` `React` `Docker` `GitHub Actions` `Azure`

<!-- Add your repo link: **[View Repository →](https://github.com/Rojinkarki/YOUR-REPO)** -->

---

### 🪐 ARES-1 Operational Technology Cyber-Defense Network

A segmented network architecture, simulated in Cisco Packet Tracer, that isolates critical life-support and control systems from untrusted endpoints.

**What I built**
- Six VLANs (10 / 20 / 30 / 40 / 50 / 60) with a dedicated native/unused VLAN 999, using router-on-a-stick and 802.1Q trunking for inter-VLAN routing
- Extended ACLs that enforce least-privilege traffic flow between zones
- Sticky-MAC port security and shutdown of unused ports to harden the access layer
- Tested unauthorized-access scenarios to confirm that compromised endpoints could not reach critical infrastructure zones

**Skills demonstrated:** network segmentation, access control, defense in depth, limiting lateral movement

`Cisco Packet Tracer` `VLANs` `ACLs` `802.1Q` `Port Security`

---

### 🔐 Py-NetSec-Toolkit

A modular Python command-line toolkit that automates common network-security and analysis tasks.

**What I built**
- TCP port scanner with service banner grabbing
- HTTP security-header analyzer
- Cryptographic hashing utilities
- Log-file analyzer that flags suspicious authentication activity
- CLI built with `argparse` and covered by automated `pytest` tests

`Python` `TCP/IP` `HTTP` `pytest`

**[View Repository →](https://github.com/Rojinkarki/py-netsec-toolkit)**

---

### 🌐 NetVault

A terminal-inspired web application for managing and showcasing network architectures, designed for networking students, CCNA/CCNP learners, Network+ candidates, and engineers building infrastructure portfolios.

`JavaScript` `Web Development` `Networking`

**[View Repository →](https://github.com/Rojinkarki/NetVault)** · **[Live Demo →](https://net-vault.vercel.app)**

---

## 💼 Experience

### IT Technician
**ComTech Group Company Pvt. Ltd.** · Kathmandu, Nepal · *Aug 2023 – Jul 2025*

Handled IT infrastructure, networking, and security for company and client environments across 15+ organizations.

- Deployed, configured, and maintained **1,000+ Windows endpoints** and enterprise applications
- Resolved hardware, software, user-access, and network incidents through root-cause analysis, restoring services quickly
- Configured routers, switches, TCP/IP settings, and endpoint security solutions on client networks
- Provided on-site and remote support, and handled OS deployment and workstation setup
- Worked with a 25-person IT team on escalated incidents and **standardized troubleshooting documentation**
- Followed a consistent workflow on every ticket: *identify → diagnose → isolate → resolve → validate → document*

**Tech:** `Windows` `Networking` `TCP/IP` `Endpoint Security` `Troubleshooting`

---

### System Administrator Intern
**Agriculture Development Bank** · Kathmandu, Nepal · *Feb 2023 – Jul 2023*

Supported a large-scale enterprise Active Directory deployment where secure authentication and reliable access were critical to daily operations.

- Supported infrastructure for **1,600+ users across 250+ bank branches** on Windows Server 2022 and Active Directory
- Managed **500+ AD user accounts**, security groups, Organizational Units, role-based permissions, and Group Policy (GPO) access controls
- Resolved **100+ incidents** involving domain authentication, account permissions, endpoint access, and network connectivity
- Joined workstations to the central domain and helped keep identity configurations consistent across branches
- Assisted with routers, switches, firewalls, inbound/outbound firewall rules, and server backup operations to support security and service continuity

**Tech:** `Active Directory` `Group Policy` `Windows Server 2022` `IAM` `Firewalls`

---

### IT Support Intern
**Naya Patrika & Baahrakhari Media** · Kathmandu, Nepal · *Jul 2022 – Nov 2022*

Provided desktop, network, and systems support in a fast-paced media environment where downtime directly affected publishing.

- Maintained **100% uptime** for daily publishing operations
- Deployed and configured **Kaspersky endpoint security** across workstation fleets, keeping protection policies consistent
- Diagnosed and fixed hardware failures, printer and peripheral errors, application issues, and LAN connectivity problems for editorial and administrative staff
- Assisted with monitoring and maintaining internal servers and with firewall and network configuration

**Tech:** `Endpoint Security` `Kaspersky` `LAN` `Windows` `Servers`

[Full details on LinkedIn →](https://www.linkedin.com/in/rojinkarki/)

---

## 🧰 Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,bash,c,js,fastapi,postgres,react,docker,git,github,linux,ubuntu,azure" alt="Tech stack" />
</p>

| | |
|---|---|
| **Security & SIEM** | Splunk, Wazuh, Sysmon, Suricata IDS, Wireshark, Threat Detection, Incident Response |
| **Systems & IAM** | Active Directory, Group Policy, Windows Server, Linux (Ubuntu, Kali), Endpoint Security |
| **Networking** | TCP/IP, VLANs, Inter-VLAN Routing, ACLs, DNS, DHCP, OPNsense, Cisco Packet Tracer |
| **Development** | Python, Bash, SQL, C, JavaScript, FastAPI, PostgreSQL, Docker, GitHub Actions |

---

## 🎓 Education & Certification

- **De Anza College**: Computer Science (Cybersecurity), Sep 2026 – Present, expected Aug 2029
- **University of Wisconsin–Green Bay**: Computer Science (Cybersecurity), GPA 3.9
- **Google Cybersecurity Professional Certificate**: Google / Coursera, Aug 2026

---

## 📫 Let's Connect

I'm happy to talk about security engineering, detection, and internship opportunities.  
**[LinkedIn](https://www.linkedin.com/in/rojinkarki/)** · **[Portfolio](https://rojinkarki.com.np)** · **[Email](mailto:karkirojin999@gmail.com)**

<p align="center"><i>Building secure systems, understanding how they work, and engineering them better.</i></p>
