# NetSentinel
## Enterprise Network Threat Monitoring and Intrusion Detection Lab

NetSentinel is a hands-on defensive cybersecurity project built in an isolated virtual lab. Its goal is to develop practical skills in network traffic analysis, monitoring, detection, and incident investigation relevant to SOC Analyst work.

## Lab environment

| Component | Details |
|---|---|
| Host operating system | Windows 11 |
| Virtualization platform | VMware Workstation Pro |
| Analysis system | Kali Linux |
| Endpoint system | Windows 10 |
| Packet analysis tool | Wireshark |
| Virtual network | VMware Host-only VMnet2 |
| Lab subnet | `192.168.20.0/24` |

The lab is intentionally isolated using a host-only virtual network. Keep it isolated unless a later exercise explicitly requires a carefully controlled network change.

## Lab inventory

| System | IPv4 address |
|---|---|
| Kali Linux | `192.168.20.101` |
| Windows 10 | `192.168.20.100` |

## Labs

| Lab | Topic | Status |
|---|---|---|
| [Lab 01 — ARP and ICMP Traffic Analysis](Labs/Lab-01-ARP-ICMP-Analysis/README.md) | ARP resolution, ICMP ping, Wireshark packet inspection | Completed |

## Repository structure

```text
NetSentinel/
├── README.md
├── Labs/
│   └── Lab-01-ARP-ICMP-Analysis/
│       ├── README.md
│       └── Screenshots/
├── PCAP_Files/
│   └── .gitkeep
└── .gitignore
```

## Planned development

- TCP and UDP traffic analysis
- DNS and DHCP analysis
- Network discovery and service enumeration in the authorized lab
- Windows firewall and connection monitoring
- IDS and SIEM integration as lab resources become available
- Threat hunting and incident investigation
- Technical reports and detection evidence

## Responsible lab use

All testing is performed on systems and networks controlled by the project owner. Do not scan, capture, or test networks without authorization. Review packet captures for credentials, tokens, personal information, and internal details before sharing them publicly.

## Project status

This repository is a work in progress. Each lab will be documented with its objective, environment, procedure, observations, evidence, and lessons learned.
