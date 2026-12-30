# Lab 05 — Windows Firewall and Network Connections

## Overview

This lab focuses on examining Windows Defender Firewall configurations, analyzing TCP network connections, and investigating listening ports and network-related processes. Both PowerShell and Windows graphical tools were used to understand endpoint network activity and firewall security.

## Objectives

- Examine Windows network configuration.
- Inspect Windows Defender Firewall profiles.
- Analyze inbound firewall rules.
- Investigate established TCP connections.
- Identify listening ports and network services.
- Use Resource Monitor for graphical network analysis.
- Understand the role of Windows Firewall in endpoint security.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows 10 |
| Virtualization | VMware Workstation |
| Network Type | VMware Host-only (VMnet2) |
| Network Address | 192.168.20.0/24 |
| Windows IP | 192.168.20.152 |
| Default Gateway | 192.168.20.1 |
| DHCP Server | 192.168.20.1 |
| DNS Server | 192.168.20.1 |

## Activities Performed

### 1. Windows Network Configuration

Used `ipconfig /all` to examine the Windows network configuration, including IPv4 address, subnet mask, default gateway, DHCP server, DNS server, and network adapter information.

### 2. Windows Firewall Profile Inspection

Executed:

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Findings:**
- Domain profile: Enabled.
- Private profile: Enabled.
- Public profile: Enabled.
- Default inbound and outbound actions were displayed as `NotConfigured`.

### 3. Inbound Firewall Rule Analysis

Executed:

```powershell
Get-NetFirewallRule -Direction Inbound |
Format-Table DisplayName, Enabled, Action, Profile -AutoSize
```

Inspected representative inbound firewall rules and examined their enabled status, actions, and associated network profiles.

### 4. TCP Connection Analysis

Executed:

```powershell
Get-NetTCPConnection |
Format-Table LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess -AutoSize
```

Examined established connections, listening endpoints, and TCP connection states.

Observed connection states included:
- Established
- Listen
- TimeWait
- CloseWait
- Bound

Several connections used TCP ports 80 and 443 for HTTP and HTTPS communication.

### 5. Listening Port Investigation

Reviewed listening TCP endpoints and identified Windows services exposed through local network interfaces.

Notable listening ports included:
- 135 — Windows RPC
- 139 — NetBIOS Session Service
- 445 — SMB
- 5040 — Windows service-related listener
- 7680 — Windows Delivery Optimization

### 6. Graphical Network Analysis

Used Windows Resource Monitor (`resmon`) to examine:

- Processes with Network Activity
- Network Activity
- TCP Connections
- Listening Ports

Also inspected Windows Defender Firewall through Control Panel and Windows Defender Firewall with Advanced Security (`wf.msc`).

Reviewed inbound rules, outbound rules, and available firewall monitoring information.

## Security Observations

1. Windows Defender Firewall was enabled across all three network profiles.
2. The system maintained multiple established connections with remote hosts.
3. Several Windows services were listening for incoming network connections.
4. Resource Monitor provided a graphical view of application-level network activity.
5. Listening ports and firewall rules should be reviewed regularly to reduce unnecessary network exposure.
6. Unfamiliar connections should be investigated using process information, destination details, and security logs rather than assumed to be malicious.

## Screenshot Evidence

| Screenshot | Description |
|---|---|
| Windows-Network-Configuration.png | Windows IP and network configuration |
| Windows-Firewall-Profiles.png | Firewall profile status |
| Windows-Firewall-Rules.png | Representative inbound firewall rules |
| Windows-Resource-Monitor-Network-Analysis.png | Graphical network activity and TCP analysis |
| Windows-Defender-Firewall-Status.png | Windows Firewall status in Control Panel |
| Windows-Firewall-Advanced-Security.png | Advanced firewall rules and monitoring interface |

## Conclusion

This lab provided practical experience in Windows endpoint firewall inspection and network connection analysis. By combining PowerShell commands with Windows graphical tools, the investigation demonstrated how to examine firewall configurations, identify network connections, inspect listening services, and understand endpoint network activity.

These skills contribute to defensive security monitoring, endpoint investigation, and SOC Analyst operations.