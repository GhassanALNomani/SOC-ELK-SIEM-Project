# 🛡️ Cybersecurity Homelab: ELK SIEM + MISP + Suricata + pfSense + DVWA + Canary Tokens

This repository documents the full design and deployment of a modern cybersecurity homelab that simulates a real Security Operations Center (SOC).  
It includes SIEM engineering, threat intelligence, IDS/IPS monitoring, firewalls, vulnerable applications, and deception technologies.

This lab is intended to help build skills in **SOC analysis, DFIR, threat hunting, detection engineering, CTI, and security monitoring**.

---

## 📘 Project Overview

This homelab combines several blue-team and red-team components:

### 🔵 Blue Team Components
- **ELK SIEM (Elasticsearch, Logstash, Kibana)**  
  Central log management, dashboards, detection rules.
- **Suricata IDS/IPS**  
  Network intrusion detection using ET rules.
- **pfSense NGFW**  
  Network segmentation, firewall controls, syslog forwarding.
- **MISP – Cyber Threat Intelligence Platform**  
  CTI ingestion, enrichment, indicator sharing.
- **Windows & Linux Endpoints**  
  Sysmon, Winlogbeat, Filebeat, Auditd.

### 🔴 Red Team Components
- **DVWA (Damn Vulnerable Web App)**  
  For web attack simulation (SQLi, XSS, CSRF…).
- **Canary Tokens / Red Canary Deception**  
  Tripwire alerts (URL, file, DNS tokens).
- **Attack Scenarios**  
  Password spraying, scanning, exploitation, malware simulation.

---

## 🎯 Project Goals

- Build and operate your own full SIEM  
- Parse and ingest security logs  
- Create detection rules and alerts  
- Perform threat hunting using real data  
- Ingest and correlate Cyber Threat Intelligence  
- Detect network-based threats using IDS/IPS  
- Simulate real attacks and analyze their artifacts  
- Document incident response processes  

---

## 🏗️ High-Level Architecture

