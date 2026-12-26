# Lab 02 — TCP and UDP Traffic Analysis

## 1. Objective

The objective of this lab was to understand TCP and UDP communication by generating network traffic between Kali Linux and Ubuntu Server and analyzing the packets using Wireshark.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Test Machine | Kali Linux |
| Kali IP | `192.168.20.101` |
| Server | Ubuntu Server |
| Ubuntu IP | `192.168.20.102` |
| Packet Analyzer | Wireshark |
| Network | VMware Host-only (VMnet2) |

## 3. TCP Traffic Analysis

A Python HTTP server was started on Ubuntu Server using port `8080`.

From Kali Linux, an HTTP request was generated using curl.

The TCP three-way handshake was observed:

1. **SYN:** Kali initiated the connection.
2. **SYN-ACK:** Ubuntu responded to the connection request.
3. **ACK:** Kali completed the handshake.

After the connection was established, an HTTP GET request was transmitted.

**Wireshark filter:**

```text
tcp.port == 8080
```

Detailed documentation: [TCP Traffic Analysis](TCP-Analysis.md)

## 4. UDP Traffic Analysis

A UDP listener was started on Ubuntu Server using port `9999`.

Kali Linux sent a test UDP message:

`NetSentinel UDP Test`

Wireshark captured the UDP datagram between the two machines.

Unlike TCP, UDP does not require a three-way handshake and does not provide built-in delivery acknowledgments.

**Wireshark filter:**

```text
udp.port == 9999
```

Detailed documentation: [UDP Traffic Analysis](UDP-Analysis.md)

## 5. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Handshake | Three-way handshake | No TCP-style handshake |
| Reliability | Reliable delivery mechanisms | No built-in delivery guarantee |
| Acknowledgments | Supported | Not built in |
| Example | HTTP | DNS (commonly) |

## 6. Security Relevance

Understanding TCP and UDP traffic is important for SOC analysts because it helps with:

- Investigating suspicious connections.
- Identifying unusual port activity.
- Analyzing repeated connection attempts.
- Understanding network communication patterns.
- Investigating potentially suspicious UDP traffic.

A packet or connection alone does not establish malicious activity. Further investigation and context are required.

## 7. Evidence and Screenshots

Screenshots are stored in the `Screenshots` directory.

- `Screenshots/Lab02_TCP_Handshake.png`
- `Screenshots/Lab02_HTTP_Analysis.png`
- `Screenshots/Lab02_UDP_Analysis.png`

## 8. Conclusion

This lab provided practical experience with TCP connection establishment, HTTP communication, and UDP datagram transmission.

Wireshark was used to inspect the network traffic and understand the differences between TCP and UDP.

**Capture handling:** The original PCAPNG file is retained locally and is not published in this repository.