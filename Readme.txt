# Cybersecurity & Network Portfolio

Hands-on security and network labs built to simulate real-world SOC, NOC, and infrastructure scenarios.
All projects are self-built using Kali Linux, Ubuntu, Cisco Packet Tracer, and VirtualBox.

---

## 📁 Project Index

| # | Project | Category | Description |
|---|---------|----------|-------------|
| 01 | [Network Fundamentals](#01-network-fundamentals) | NOC / Infrastructure | VLAN, trunking, and topology simulation |
| 02 | [SIEM Log Analysis - Splunk](#02-siem-log-analysis---splunk) | SOC | Web log ingestion and basic querying in Splunk |
| 03 | [PostgreSQL Pentest](#03-postgresql-pentest) | Penetration Testing | RCE and persistence via cron job exploitation |
| 04 | [NoSQL Injection - MongoDB](#04-nosql-injection---mongodb) | Penetration Testing | Authentication bypass via MongoDB operator injection |
| 05 | [CTF - Cookie Monster](#05-ctf---cookie-monster) | CTF | Web challenge from PociCTF |
| 06 | [Network Pentest - VM Lab](#06-network-pentest---vm-lab) | Penetration Testing | Full attack simulation on a provided VM target |

---

## 01. Network Fundamentals

**Category:** NOC / Infrastructure  
**Tools:** Cisco Packet Tracer

Topology simulation covering VLAN configuration, trunking between switches, and basic routing setup.
Designed to demonstrate foundational network segmentation skills relevant to NOC and infrastructure roles.

---

## 02. SIEM Log Analysis - Splunk

**Category:** SOC  
**Tools:** Splunk  
**Status:** 🔄 In Progress

Basic log ingestion and search query practice using Splunk.
Currently expanding to include dashboards, alert rules, and detection use cases.

---

## 03. PostgreSQL Pentest

**Category:** Penetration Testing  
**Tools:** Kali Linux, PostgreSQL, Metasploit / manual exploitation

Exploitation lab covering:
- Service enumeration and version fingerprinting
- PostgreSQL credential attack
- Remote Code Execution (RCE) via database commands
- Persistence establishment using cron job scheduling

---

## 04. NoSQL Injection - MongoDB

**Category:** Penetration Testing  
**Tools:** Kali Linux, Burp Suite / manual injection

Authentication bypass lab using MongoDB comparison operator injection.  
By injecting operators into both username and password fields, the authentication query is manipulated to match any valid user record — often returning a privileged account.

Covers:
- Injection point identification
- Operator-based bypass logic
- Exploitation of authentication flow weaknesses

---

## 05. CTF - Cookie Monster

**Category:** CTF  
**Event:** PociCTF  
**Tools:** Kali Linux, browser dev tools

Web-based CTF challenge focused on cookie manipulation and session exploitation.

---

## 06. Network Pentest - VM Lab

**Category:** Penetration Testing  
**Tools:** Kali Linux, VirtualBox, provided target VM (Cyber Academy)

Full attack simulation on a pre-configured vulnerable VM:
- Network reconnaissance
- Service enumeration
- Exploitation using Kali Linux toolset
- Post-exploitation documentation

---

## 🔗 Related Standalone Repositories

| Repository | Description |
|---|---|
| [cisco-nat-firewall](https://github.com/Aullli/cisco_nat_firewall) | NAT overload (PAT) and ACL-based firewall simulation in Cisco Packet Tracer |
| [network-and-incident-handling-linux](https://github.com/Aullli/network_and_incident_handling_linux) | NOC-style incident simulation: detection, troubleshooting, and service recovery on Linux |
| [soc-ssh-bruteforce-detection-lab](https://github.com/Aullli/soc-ssh-bruteforce-detection-lab) | SSH brute force attack simulation with log-based detection using auth.log analysis |

## 📫 Contact

- LinkedIn: https://linkedin.com/in/aulia-rahmah-449122237
- Email: blaauliarahmah@gmail.com
