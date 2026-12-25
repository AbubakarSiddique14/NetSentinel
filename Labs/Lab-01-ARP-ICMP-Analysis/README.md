# Lab 01 — ARP and ICMP Traffic Analysis

**Project:** NetSentinel  
**Focus:** Network fundamentals and packet analysis  
**Status:** Completed

## 1. Objective

Build and verify communication between two virtual machines on an isolated host-only network, then use Wireshark to identify and interpret Address Resolution Protocol (ARP) and Internet Control Message Protocol (ICMP) packets.

## 2. Lab environment

| Component | Details |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual network | VMnet2, Host-only |
| Network | `192.168.20.0/24` |
| Subnet mask | `255.255.255.0` |
| Kali Linux | `192.168.20.101` |
| Windows 10 | `192.168.20.100` |
| Packet analyzer | Wireshark |

The lab network was configured as a host-only network to keep the exercise separate from the physical LAN.

## 3. Procedure

1. Created VMware host-only network VMnet2 with subnet `192.168.20.0/24`.
2. Connected the Kali Linux and Windows 10 virtual machines to VMnet2.
3. Verified the virtual machines' IP addresses.
4. Configured a narrowly scoped Windows Firewall inbound ICMPv4 Echo Request rule allowing the Kali VM (`192.168.20.101`) to ping the Windows VM (`192.168.20.100`).
5. Started a Wireshark capture on the relevant VMware virtual network interface.
6. Generated ICMP traffic by pinging Windows from Kali.
7. Used the Wireshark display filter:

```text
arp || icmp
```

## 4. Results and observations

### ARP

The capture showed an ARP request from Kali asking which device owned `192.168.20.100`, followed by an ARP reply from Windows providing its MAC address.

ARP resolves an IPv4 address to a link-layer MAC address on the local network. The request is typically broadcast; the reply is generally unicast to the requester.

### ICMP

The capture showed ICMP Echo Requests from Kali to Windows and corresponding Echo Replies from Windows to Kali.

The ping test completed successfully:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

This confirmed IP-level reachability between the two lab VMs at the time of testing.

### TTL

The observed ICMP packets showed TTL values of 64 for the Kali-originated requests and 128 for the Windows-originated replies. These are the TTL values visible in the capture; they are consistent with common default initial TTL values, but TTL alone should not be treated as definitive operating-system identification.

## 5. Key learning outcomes

- Understood how ARP resolves a local IPv4 address to a MAC address.
- Distinguished ARP requests from ARP replies.
- Identified ICMP Echo Requests and Echo Replies.
- Used a Wireshark display filter to isolate relevant traffic.
- Read packet source and destination information.
- Observed TTL values and understood their purpose.
- Verified communication between two VMs on an isolated virtual network.

## 6. Evidence

Add your own Wireshark screenshot(s) to the `Screenshots/` directory and link them below. Do not use illustrative or unrelated screenshots as evidence.

Example Markdown image reference (replace the filename with your actual screenshot):

```markdown
![Wireshark ARP and ICMP capture](Screenshots/arp-icmp-capture.png)
```

## 7. Security and privacy notes

- The exercise was conducted on a host-only virtual network.
- The Windows Firewall rule was scoped to the Kali and Windows lab IP addresses and ICMPv4 Echo Requests.
- Review packet captures before publishing. Captures may contain internal addresses, hostnames, credentials, session tokens, or other sensitive data.
- Do not publish raw PCAP/PCAPNG files unless they have been reviewed and sanitized.

## 8. Conclusion

The two virtual machines communicated successfully on the isolated VMnet2 network. Wireshark provided packet-level evidence of ARP address resolution and ICMP reachability testing. This establishes a foundation for subsequent TCP, UDP, DNS, and defensive network-monitoring exercises.
