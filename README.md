# NetSentinel
### Enterprise Network Threat Monitoring & Intrusion Detection Lab

NetSentinel is a hands-on defensive cybersecurity project designed to develop practical skills in network traffic analysis, firewall management, security monitoring, intrusion detection, and incident investigation.

The project uses an isolated virtual lab to simulate enterprise network environments, investigate network activity, identify potential security issues, and document defensive security operations.

## Project Objectives

- Analyze network traffic and communication protocols.
- Perform network discovery and service enumeration.
- Configure and investigate network firewalls.
- Deploy and manage intrusion detection capabilities.
- Monitor endpoint and network security events.
- Develop practical SOC Analyst investigation skills.

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Platform | VMware Workstation Pro |
| Security Analysis System | Kali Linux |
| Endpoint System | Windows 10 |
| Monitoring Server | Ubuntu Server |
| Firewall | pfSense |
| Network Analysis | Wireshark |
| Intrusion Detection | Suricata |
| Network Scanning | Nmap |
| Network Type | VMware Host-only (VMnet2) |
| Network Subnet | `192.168.20.0/24` |

## Network Architecture

| System | IP Address |
|---|---|
| pfSense Firewall (LAN) | `192.168.20.1` |
| Kali Linux | `192.168.20.150` |
| Windows 10 | `192.168.20.152` |
| Ubuntu Server | `192.168.20.102` |

The lab uses pfSense as its LAN gateway and DHCP server. Virtual machines communicate through an isolated VMware host-only network.

## Project Progress

### Phase 1 — Network Traffic Analysis

| Lab | Topic | Status |
|---|---|---|
| Lab 01 | ARP and ICMP Traffic Analysis | Completed |
| Lab 02 | TCP and UDP Traffic Analysis | Completed |
| Lab 03 | DNS and DHCP Traffic Analysis | Completed |

### Phase 2 — Network Security and Firewall Management

| Lab | Topic | Status |
|---|---|---|
| Lab 04 | Network Discovery and Enumeration | Completed |
| Lab 05 | Windows Firewall and Network Connections | Completed |
| Lab 06 | pfSense Firewall Configuration and Management | Planned |

### Phase 3 — Intrusion Detection System (IDS)

- Suricata IDS Deployment and Configuration
- IDS Rule Management
- Network Attack Detection
- Alert Analysis and Investigation

### Phase 4 — Security Information and Event Management (SIEM)

- Wazuh SIEM Deployment
- Endpoint Monitoring
- Log Collection and Analysis
- Security Alert Monitoring

### Phase 5 — Threat Hunting and Incident Investigation

- Network Threat Hunting
- Suspicious Activity Investigation
- Security Event Correlation
- Incident Analysis and Documentation

### Phase 6 — SOC Investigation and Reporting

- End-to-End Security Investigation
- Incident Documentation
- Investigation Findings and Recommendations
- Final SOC Analyst Report

## Skills & Technologies

**Network Analysis**
- Wireshark
- TCP/IP, UDP, ARP, ICMP, DNS and DHCP
- Packet inspection and traffic analysis

**Network Security**
- Nmap network discovery and service enumeration
- pfSense firewall administration
- Windows Defender Firewall
- Network security configuration

**Security Monitoring**
- Suricata IDS
- Security event analysis
- Network monitoring and investigation

**Systems & Administration**
- Kali Linux
- Windows 10
- Ubuntu Server
- VMware Workstation

**Professional Skills**
- Technical documentation
- Security evidence collection
- Network troubleshooting
- Defensive security investigation

## Repository Structure

```text
NetSentinel/
├── README.md
├── Labs/
│   ├── Lab-01-ARP-ICMP-Analysis/
│   ├── Lab-02-TCP-UDP-Analysis/
│   ├── Lab-03-DNS-DHCP-Analysis/
│   ├── Lab-04-Network-Discovery-Enumeration/
│   └── Lab-05-Windows-Firewall-Network-Connections/
├── PCAP_Files/
└── .gitignore
```

Each lab contains its own documentation and supporting screenshot evidence where applicable.

## Responsible Use

All activities are conducted within an isolated virtual laboratory using systems and networks under authorized control. Network captures and screenshots are reviewed for sensitive information before publication.

## Project Status

**Status:** Ongoing

**Primary Focus:** Defensive Cybersecurity | Network Security | Security Monitoring | Intrusion Detection | SOC Analysis

This project is continuously evolving through practical laboratory exercises, technical documentation, and defensive security investigations.