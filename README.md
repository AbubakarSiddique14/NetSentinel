# NetSentinel

### Enterprise Network Security Monitoring & Intrusion Detection Lab

**A practical cybersecurity portfolio project focused on network defense, security monitoring, traffic analysis, and incident investigation.**

NetSentinel is a hands-on cybersecurity lab built to simulate essential defensive security operations in a controlled virtual enterprise network. It brings together network infrastructure, firewall administration, packet analysis, intrusion detection, and security monitoring to develop practical skills relevant to Security Operations Center (SOC) environments.

The project follows a structured, evidence-based approach: each lab includes practical implementation, technical observations, documented results, and supporting screenshots.

---

## Project Overview

The primary goal of NetSentinel is to build practical defensive cybersecurity capabilities through progressively challenging network security exercises.

**Key objectives:**

- Analyze network traffic and understand communication protocols.
- Discover network devices and investigate exposed services.
- Configure and evaluate network firewall policies.
- Monitor endpoint and network connections.
- Deploy intrusion detection and security monitoring technologies.
- Investigate suspicious activity and analyze security events.
- Produce clear technical documentation and investigation reports.

## Lab Infrastructure & Architecture

NetSentinel operates within an isolated virtual environment using VMware Workstation Pro.

| Component           | Role                               | IP Address       |
| ------------------- | ---------------------------------- | ---------------- |
| pfSense             | Network Firewall & Gateway         | `192.168.20.1`   |
| Kali Linux          | Security Analysis & Testing        | `192.168.20.150` |
| Windows 10          | Endpoint Security Monitoring       | `192.168.20.152` |
| Ubuntu Server       | Security Monitoring Infrastructure | `192.168.20.102` |
| VMware Host Adapter | Host Network Interface             | `192.168.20.254` |

**Network configuration:**

- Internal network: `192.168.20.0/24`
- Virtualization: VMware Workstation Pro
- Network type: Host-only virtual network
- Firewall WAN: `192.168.44.135`

### Technology Stack

| Category                   | Technologies                          |
| -------------------------- | ------------------------------------- |
| Virtualization             | VMware Workstation Pro                |
| Firewall                   | pfSense                               |
| Operating Systems          | Kali Linux, Windows 10, Ubuntu Server |
| Packet Analysis            | Wireshark                             |
| Network Discovery          | Nmap                                  |
| Intrusion Detection        | Suricata                              |
| SIEM & Security Monitoring | Wazuh                                 |
| Version Control            | Git, GitHub                           |

---

## Practical Labs & Project Progress

The project is organized into progressive phases, each targeting a different area of defensive cybersecurity.

### Phase 01 — Network Traffic Analysis

![Labs Completed](https://img.shields.io/badge/Labs_Completed-3-success)

Developing foundational knowledge of network communication, packet inspection, and protocol analysis.

| Lab | Practical Exercise          | Key Skills                                               |
| --- | --------------------------- | -------------------------------------------------------- |
| 01  | ARP & ICMP Traffic Analysis | ARP inspection, ICMP analysis, packet capture            |
| 02  | TCP & UDP Traffic Analysis  | Transport protocols, ports, connection analysis          |
| 03  | DNS & DHCP Traffic Analysis | DNS resolution, DHCP DORA process, network configuration |

**Practical outcome:** Captured and analyzed network traffic using Wireshark and investigated how devices communicate across the virtual network.

### Phase 02 — Network Security & Firewall Management

![Labs Completed](https://img.shields.io/badge/Labs_Completed-3-success)

Exploring network discovery, endpoint firewall controls, and centralized network traffic filtering.

| Lab | Practical Exercise                          | Key Skills                                                              |
| --- | ------------------------------------------- | ----------------------------------------------------------------------- |
| 04  | Network Discovery & Enumeration             | Nmap host discovery, port scanning, service identification              |
| 05  | Windows Firewall & Network Connections      | Firewall profile inspection, rule analysis, TCP connection monitoring   |
| 06  | pfSense Firewall Configuration & Management | Firewall rule configuration, ICMP filtering, firewall log investigation |

**Practical outcome:** Identified active network devices and exposed services, inspected Windows firewall configurations, and implemented a controlled pfSense blocking rule. Verified blocked traffic through firewall logs and confirmed connectivity restoration after removing the temporary rule.

### Phase 03 — Intrusion Detection & Prevention

![Status](https://img.shields.io/badge/Status-Planned-blue)

- Suricata IDS deployment and configuration.
- Intrusion detection rule management.
- Network traffic inspection and alert generation.
- Detection and investigation of suspicious network activity.

### Phase 04 — Security Information & Event Management

![Status](https://img.shields.io/badge/Status-Planned-blue)

- Wazuh SIEM deployment.
- Endpoint agent integration.
- Centralized log collection and analysis.
- Security alert investigation and event correlation.

### Phase 05 — Threat Hunting & Incident Investigation

![Status](https://img.shields.io/badge/Status-Planned-blue)

- Investigation of suspicious network activity.
- Identification of abnormal communication patterns.
- Security event correlation.
- Threat hunting exercises and evidence analysis.

### Phase 06 — SOC Investigation & Reporting

![Status](https://img.shields.io/badge/Status-Planned-blue)

- Practical SOC investigation scenarios.
- Security incident analysis.
- Evidence collection and documentation.
- Incident response workflows.
- Professional technical investigation reports.

---

## Skills Demonstrated

The completed practical exercises provide experience in the following areas:

**Network Security**

- Network discovery and enumeration.
- TCP, UDP, ARP, ICMP, DNS, and DHCP analysis.
- Port scanning and service identification.
- Network firewall configuration and traffic filtering.

**Security Monitoring & Analysis**

- Packet capture and inspection.
- Windows firewall rule examination.
- Network connection and listening-port inspection.
- Firewall log analysis.
- Network connectivity testing and troubleshooting.

**Technical Documentation**

- Structured lab documentation.
- Evidence collection through screenshots.
- Recording technical observations and test results.
- Git-based version control and project management.

---

## Repository Structure

```text
NetSentinel/
│
├── README.md
│
├── Labs/
│   ├── Lab-01-ARP-ICMP-Analysis/
│   ├── Lab-02-TCP-UDP-Analysis/
│   ├── Lab-03-DNS-DHCP-Analysis/
│   ├── Lab-04-Network-Discovery-Enumeration/
│   ├── Lab-05-Windows-Firewall-Network-Connections/
│   └── Lab-06-pfSense-Firewall-Configuration/
│
├── PCAP_Files/
│
└── .gitignore
```

Each completed lab contains its own README documentation and supporting screenshots. Packet captures and other evidence are maintained where applicable.

---

## Project Methodology

Each lab follows a practical workflow:

1. **Plan:** Define the objective and testing environment.
2. **Implement:** Configure the required tools and infrastructure.
3. **Test:** Perform controlled network or security exercises.
4. **Analyze:** Examine traffic, logs, and observed behavior.
5. **Document:** Record findings and capture supporting evidence.
6. **Review:** Verify results and clean up temporary configurations.

---

## Responsible Security Testing

All activities are conducted within an isolated, controlled virtual lab environment. Security testing and network analysis are performed only on systems and networks for which authorization has been granted.

---

## Current Project Status

| Project Phase                                     | Status    |
| ------------------------------------------------- | --------- |
| Phase 01 — Network Traffic Analysis               | Completed |
| Phase 02 — Network Security & Firewall Management | Completed |
| Phase 03 — Intrusion Detection & Prevention       | Planned   |
| Phase 04 — SIEM & Security Monitoring             | Planned   |
| Phase 05 — Threat Hunting & Investigation         | Planned   |
| Phase 06 — SOC Investigation & Reporting          | Planned   |

**6 practical labs completed across 2 project phases.**

NetSentinel is an ongoing practical learning and portfolio project. Its objective is to strengthen hands-on defensive cybersecurity skills through implementation, testing, investigation, and technical documentation.

---

**Project Repository:** [NetSentinel on GitHub](https://github.com/AbubakarSiddique14/NetSentinel)
