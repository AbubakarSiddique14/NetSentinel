# Lab 03 — DNS and DHCP Traffic Analysis

**Project:** NetSentinel  
**Focus:** DNS resolution, DHCP address allocation, and network traffic analysis  
**Status:** Completed

## 1. Objective

The objective of this lab was to understand DNS resolution and DHCP address allocation by generating network traffic in the NetSentinel virtual lab and analyzing the packets using Wireshark.

The lab focused on identifying DNS queries and responses, understanding DHCP DORA operations, and verifying the network configuration assigned by the pfSense firewall.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2, Host-only |
| Network | `192.168.20.0/24` |
| Subnet Mask | `255.255.255.0` |
| Kali Linux | `192.168.20.150` |
| pfSense LAN | `192.168.20.1` |
| Windows 10 | `192.168.20.100` |
| Ubuntu Server | `192.168.20.102` |
| Packet Analyzer | Wireshark |
| Firewall and DHCP Server | pfSense |

The lab used an isolated VMware host-only network for internal traffic analysis. pfSense provided DHCP and DNS services to the lab network.

## 3. DNS Traffic Analysis

DNS (Domain Name System) translates domain names into IP addresses.

DNS queries were generated from Kali Linux using:

```bash
nslookup example.com
```

Wireshark was used to capture and inspect DNS queries and responses.

**Wireshark display filter:**

```text
dns
```

### A Record Analysis

An A-record query was used to request the IPv4 addresses associated with `example.com`.

Observed IPv4 responses:

- `104.20.23.154`
- `172.66.147.243`

The DNS response was received from the pfSense DNS server at `192.168.20.1`.

### AAAA Record Analysis

An AAAA-record query was used to request IPv6 addresses.

Observed IPv6 responses:

- `2606:4700:10::6814:179a`
- `2606:4700:10::ac42:93f3`

The analysis demonstrated how DNS supports both IPv4 and IPv6 address resolution.

## 4. DHCP Traffic Analysis

DHCP (Dynamic Host Configuration Protocol) automatically assigns network configuration to clients.

The pfSense DHCP server was configured on the LAN network with the following address pool:

- Start address: `192.168.20.150`
- End address: `192.168.20.199`

Wireshark was used to capture DHCP traffic.

**Wireshark display filter:**

```text
bootp
```

### DHCP DORA Process

The complete DHCP DORA sequence was successfully captured.

1. **Discover:** Kali broadcast a request to locate an available DHCP server.
2. **Offer:** pfSense offered an available IP address.
3. **Request:** Kali requested the offered IP address.
4. **ACK:** pfSense acknowledged the request and confirmed the lease.

### DHCP ACK Analysis

The DHCP ACK packet was inspected to verify the assigned network configuration.

| DHCP Parameter | Observed Value |
|---|---|
| Client IP Address | `192.168.20.150` |
| DHCP Server Identifier | `192.168.20.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.20.1` |
| DNS Server | `192.168.20.1` |

This confirmed that pfSense successfully assigned the correct network configuration to Kali Linux.

## 5. Network Connectivity Verification

After completing DNS and DHCP analysis, connectivity was tested from Kali Linux.

The following tests were successful:

| Test | Destination | Result |
|---|---|---|
| Gateway Connectivity | `192.168.20.1` | Successful |
| Internet Connectivity | `1.1.1.1` | Successful |
| DNS Resolution | `example.com` | Successful |

The tests confirmed that Kali received a valid network configuration and could communicate through pfSense.

## 6. Security Relevance

Understanding DNS and DHCP traffic is important for SOC analysts because these protocols provide useful information during network investigations.

This lab demonstrated how to:

- Identify DNS queries and responses.
- Analyze A and AAAA DNS records.
- Identify DHCP Discover, Offer, Request, and ACK messages.
- Identify DHCP servers through the Server Identifier option.
- Investigate assigned IP addresses and network configuration.
- Recognize unexpected DHCP servers and potential DNS configuration anomalies.

Unexpected DNS responses or unauthorized DHCP servers can indicate network misconfiguration or suspicious activity and should be investigated.

## 7. Evidence and Screenshots

The following screenshots document the practical work:

- `Screenshots/DNS-Traffic-Capture.png`
- `Screenshots/DNS-Response-Analysis.png`
- `Screenshots/DNS-AAAA-Query.png`
- `Screenshots/DHCP-DORA-Capture.png`
- `Screenshots/DHCP-Offer-ACK-Analysis.png`

The original packet capture files are retained locally and are not published in the repository.

## 8. Conclusion

This lab provided practical experience in DNS and DHCP traffic analysis using Wireshark.

DNS A and AAAA queries were successfully captured and analyzed. The complete DHCP DORA process was captured, and the DHCP ACK confirmed that pfSense assigned the correct IP address and network configuration to Kali Linux.

Gateway connectivity, internet connectivity, and DNS resolution were also verified successfully.

This lab strengthened practical understanding of network services and their importance in defensive network monitoring and SOC investigations.

**Capture handling:** Original PCAP/PCAPNG files are retained locally and are not published in this repository.