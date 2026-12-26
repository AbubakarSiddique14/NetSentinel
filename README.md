# NetSentinel
### Enterprise Network Threat Monitoring & Intrusion Detection Lab

NetSentinel is a hands-on defensive cybersecurity project focused on network traffic analysis, security monitoring, intrusion detection, and incident investigation in an isolated virtual lab.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | VMware Workstation Pro |
| Analysis System | Kali Linux |
| Endpoint | Windows 10 |
| Monitoring Server | Ubuntu Server |
| Tools | Wireshark, Suricata |
| Network | VMware Host-only VMnet2 |
| Subnet | `192.168.20.0/24` |

## Network Inventory

| System | IP Address |
|---|---|
| Kali Linux | `192.168.20.101` |
| Windows 10 | `192.168.20.100` |
| Ubuntu Server | `192.168.20.102` |

## Completed Labs

| Lab | Topic | Status |
|---|---|---|
| [Lab 01](Labs/Lab-01-ARP-ICMP-Analysis/README.md) | ARP and ICMP Traffic Analysis | Completed |
| [Lab 02](Labs/Lab-02-TCP-UDP-Analysis/README.md) | TCP and UDP Traffic Analysis | Completed |

## Skills & Technologies

- Network traffic analysis with Wireshark.
- TCP, UDP, ARP, ICMP and HTTP inspection.
- Linux server administration.
- Network monitoring and intrusion detection with Suricata.
- Virtual network configuration and troubleshooting.
- Technical documentation and security investigation.

## Project Roadmap

- [ ] DNS and DHCP analysis.
- [ ] Network discovery and service enumeration.
- [ ] Firewall configuration and network segmentation.
- [ ] Advanced Suricata detection and alert investigation.
- [ ] Zeek and Wazuh integration.
- [ ] Threat hunting and incident response.

## Repository Structure

```text
NetSentinel/
├── README.md
├── Labs/
│   ├── Lab-01-ARP-ICMP-Analysis/
│   └── Lab-02-TCP-UDP-Analysis/
├── PCAP_Files/
└── .gitignore
```

## Responsible Use

All experiments are performed in an isolated lab using authorized systems. Packet captures are reviewed for sensitive information before public sharing.

---

**Project Status:** Ongoing  
**Focus:** Defensive Security | Network Monitoring | SOC Analysis | Intrusion Detection