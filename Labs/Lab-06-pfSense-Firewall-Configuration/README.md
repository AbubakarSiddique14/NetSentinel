# Lab 06 — pfSense Firewall Configuration and Management

## Overview
This lab demonstrates firewall configuration and traffic control using pfSense. The objective was to inspect existing firewall rules, implement a temporary traffic-blocking rule, analyze firewall logs, and verify network connectivity after removing the rule.

## Objectives
- Inspect pfSense network interfaces.
- Examine existing LAN firewall rules.
- Configure a temporary ICMP blocking rule.
- Test firewall behavior from Kali Linux.
- Analyze blocked traffic in pfSense firewall logs.
- Verify network connectivity after removing the rule.

## Lab Environment

| Component | Configuration |
|---|---|
| Firewall | pfSense |
| Testing Machine | Kali Linux |
| LAN Gateway | 192.168.20.1 |
| Kali IP | 192.168.20.150 |
| WAN IP | 192.168.44.135 |
| Network | 192.168.20.0/24 |

## Lab Activities

### 1. Interface Inspection
Inspected the pfSense WAN and LAN interface assignments and verified their IP configurations through the dashboard.

### 2. Existing Firewall Rule Analysis
Examined the existing LAN pass rule:

- Action: Pass
- Interface: LAN
- Address Family: IPv4
- Protocol: Any
- Source: LAN subnet
- Destination: Any

This rule permits IPv4 traffic originating from the LAN subnet to any destination, subject to other firewall rules and restrictions.

### 3. Temporary ICMP Blocking Rule
Created a temporary firewall rule with the following configuration:

| Setting | Value |
|---|---|
| Action | Block |
| Interface | LAN |
| Address Family | IPv4 |
| Protocol | ICMP |
| Source | 192.168.20.150 |
| Destination | 1.1.1.1 |
| Logging | Enabled |
| Description | NetSentinel - Block Kali ICMP Test |

The rule was placed above the existing LAN pass rule.

### 4. Firewall Rule Testing
Executed the following command from Kali Linux:

`ping -c 4 1.1.1.1`

**Result:** Four packets transmitted, zero received, and 100% packet loss.

The result was consistent with the temporary ICMP blocking rule.

### 5. Firewall Log Analysis
Inspected the pfSense firewall logs and observed the blocked ICMP traffic associated with the test rule.

### 6. Rule Removal and Connectivity Verification
Removed the temporary blocking rule and applied the changes.

Repeated the ping test from Kali Linux.

**Result:** ICMP replies were received again, confirming that connectivity was restored after removing the temporary rule.

## Security Observations
- Firewall rules determine which network traffic is permitted or blocked.
- Rule ordering is important because an earlier matching rule can determine how traffic is handled.
- Firewall logging provides useful evidence for investigating blocked network traffic.
- Temporary firewall rules should be removed after controlled testing to avoid unintended network restrictions.

## Screenshot Evidence

| Screenshot | Description |
|---|---|
| pfSense-Interface-Configuration.png | WAN and LAN interface configuration |
| pfSense-Firewall-Rules.png | Existing LAN firewall rules |
| pfSense-ICMP-Blocking-Rule.png | Temporary ICMP blocking rule |
| Firewall-Rule-Testing.png | Kali ICMP blocking test |
| pfSense-Firewall-Logs.png | Firewall log evidence |
| Firewall-Connectivity-Restored.png | Successful connectivity after rule removal |

## Conclusion
This lab provided practical experience with pfSense firewall management, rule configuration, traffic filtering, and firewall log analysis. The testing demonstrated how a specific firewall rule can block selected network traffic and how removing that rule restores the previous connectivity behavior.

## Skills Practiced
- pfSense Firewall Management
- Network Traffic Filtering
- Firewall Rule Configuration
- ICMP Traffic Analysis
- Firewall Log Investigation
- Network Connectivity Testing