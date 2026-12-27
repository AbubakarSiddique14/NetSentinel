# 🛡️ NetSentinel

### Enterprise Network Threat Monitoring & Intrusion Detection Lab

**A hands-on defensive cybersecurity project focused on network visibility, threat detection, security monitoring, threat hunting, and incident investigation.**

\<p align="center">   \<strong>NETWORK SECURITY • SOC OPERATIONS • THREAT DETECTION • INCIDENT RESPONSE\</strong> \</p>

---

## 📌 Project Overview

**NetSentinel** is a practical cybersecurity lab designed to simulate an enterprise network monitoring and security investigation environment.

The project involves building and configuring a virtual network infrastructure, analyzing network traffic, deploying intrusion detection capabilities, collecting security logs, and investigating suspicious activities.

Rather than focusing only on theoretical concepts, NetSentinel emphasizes practical implementation, technical documentation, security analysis, and evidence-based investigations.

### 🎯 Project Objectives

- Build an isolated enterprise-style virtual network environment.
- Understand and analyze network communication protocols.
- Configure and manage firewall security policies.
- Deploy and configure network intrusion detection.
- Implement centralized security monitoring.
- Investigate suspicious network and endpoint activities.
- Develop practical SOC analysis and incident response skills.

---

## 🏗️ Lab Architecture

NetSentinel uses VMware Workstation to create an isolated virtual cybersecurity environment.

### Network Topology

```text
                    INTERNET
                        |
                   VMware NAT
                        |
                  pfSense Firewall
                   WAN: 192.168.44.135
                   LAN: 192.168.20.1
                        |
              VMware Host-only VMnet2
                   192.168.20.0/24
                        |
        +---------------+---------------+
        |               |               |
     Kali Linux      Windows 10     Ubuntu Server
     .150            .100           .102
     Analysis        Endpoint       Monitoring
                                     & IDS
```

### Lab Environment

| Component             | Configuration             |
| --------------------- | ------------------------- |
| Host Operating System | Windows 11                |
| Virtualization        | VMware Workstation Pro    |
| Firewall              | pfSense                   |
| Security Analysis     | Kali Linux                |
| Endpoint System       | Windows 10                |
| Monitoring Server     | Ubuntu Server             |
| Network Analyzer      | Wireshark                 |
| Intrusion Detection   | Suricata                  |
| Virtual Network       | VMware VMnet2 (Host-only) |
| Internal Subnet       | `192.168.20.0/24`         |

### Network Inventory

| System          | IP Address       | Purpose                        |
| --------------- | ---------------- | ------------------------------ |
| pfSense LAN     | `192.168.20.1`   | Firewall, gateway and DHCP/DNS |
| Windows 10      | `192.168.20.100` | Endpoint testing               |
| Ubuntu Server   | `192.168.20.102` | Monitoring and IDS             |
| Kali Linux      | `192.168.20.150` | Security analysis              |
| Windows 11 Host | `192.168.20.254` | Host management                |

*Note: Network addresses reflect the current lab configuration and may change as the environment evolves.*

---

## 🧪 Practical Labs

The project is organized into practical labs covering different areas of defensive cybersecurity.

| Lab   | Topic                                             | Status      |
| ----- | ------------------------------------------------- | ----------- |
| 01    | ARP and ICMP Traffic Analysis                     | ✅ Completed |
| 02    | TCP and UDP Traffic Analysis                      | ✅ Completed |
| 03    | DNS and DHCP Traffic Analysis                     | ✅ Completed |
| 04    | Network Discovery and Enumeration                 | ⏳ Planned   |
| 05    | Windows Firewall and Network Connections          | ⏳ Planned   |
| 06    | pfSense Firewall Configuration and Management     | ⏳ Planned   |
| 07    | Suricata IDS Deployment                           | ⏳ Planned   |
| 08    | Suricata Rule Management                          | ⏳ Planned   |
| 09    | Network Attack Detection                          | ⏳ Planned   |
| 10    | Security Alert Investigation                      | ⏳ Planned   |
| 11–14 | Wazuh SIEM and Endpoint Monitoring                | ⏳ Planned   |
| 15–18 | Threat Hunting and Incident Investigation         | ⏳ Planned   |
| 19–22 | Integrated SOC Monitoring and Final Investigation | ⏳ Planned   |

Explore the practical documentation in the [**Labs**](./Labs/) directory.

---

## 🛠️ Technologies & Tools

| Technology         | Purpose                              |
| ------------------ | ------------------------------------ |
| VMware Workstation | Virtual lab infrastructure           |
| Kali Linux         | Security analysis and testing        |
| pfSense            | Firewall and network management      |
| Wireshark          | Network packet analysis              |
| Suricata           | Network intrusion detection          |
| Ubuntu Server      | Monitoring infrastructure            |
| Windows 10         | Endpoint security testing            |
| Wazuh              | Planned SIEM and endpoint monitoring |

---

## 🔍 Skills Being Developed

### Network Analysis

- Packet capture and inspection.
- TCP, UDP, ARP and ICMP analysis.
- DNS and DHCP investigation.
- Network communication troubleshooting.

### Network Security

- Firewall configuration.
- Network segmentation.
- DHCP and DNS security monitoring.
- Intrusion detection and rule management.

### SOC Operations

- Security event monitoring.
- Alert investigation.
- Log analysis and correlation.
- Threat hunting.
- Incident investigation and reporting.

### Technical Skills

- Linux administration.
- Virtual network configuration.
- Security tool deployment.
- Technical documentation.
- Evidence collection and analysis.

---

## 📂 Repository Structure

```text
NetSentinel/
│
├── README.md
│
├── Labs/
│   ├── Lab-01-ARP-ICMP-Analysis/
│   ├── Lab-02-TCP-UDP-Analysis/
│   └── Lab-03-DNS-DHCP-Analysis/
│
├── PCAP_Files/
│
└── .gitignore
```

Each practical lab contains its own documentation and supporting screenshots.

Original packet captures are retained locally and are not published in the repository.

---

## 🚀 Project Roadmap

NetSentinel is being developed in several phases:

| Phase   | Focus Area                                 |
| ------- | ------------------------------------------ |
| Phase 1 | Network Traffic Analysis                   |
| Phase 2 | Network Security and Firewall Management   |
| Phase 3 | Intrusion Detection with Suricata          |
| Phase 4 | SIEM and Endpoint Monitoring with Wazuh    |
| Phase 5 | Threat Hunting and Incident Investigation  |
| Phase 6 | Integrated SOC Investigation and Reporting |

The objective is to gradually integrate these technologies into one practical security monitoring environment.

---

## 📸 Evidence & Documentation

Every practical lab includes technical documentation and selected screenshots demonstrating the configuration, packet captures, observations, and verification results.

The evidence is organized inside the corresponding lab directories.

---

## 🔐 Responsible Use

All experiments are conducted within an isolated virtual lab using systems and resources under authorized control.

This project is intended for defensive cybersecurity education, security monitoring, and practical SOC skill development.

---

## 📈 Project Status

**Status:** Active Development

**Project Focus:** Defensive Cybersecurity | Network Monitoring | SOC Analysis | Intrusion Detection | Threat Hunting

**Repository:** [NetSentinel](https://github.com/AbubakarSiddique14/NetSentinel)

---

*Building practical defensive cybersecurity skills through implementation, investigation, and continuous learning.*
