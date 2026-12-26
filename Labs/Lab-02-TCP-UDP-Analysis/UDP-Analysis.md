# UDP Traffic Analysis

## 1. Objective

The objective of this experiment was to generate UDP traffic between Kali Linux and Ubuntu Server and inspect the transmitted datagram using Wireshark.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Test Machine | Kali Linux |
| Kali IP Address | `192.168.20.101` |
| Receiving Machine | Ubuntu Server |
| Ubuntu IP Address | `192.168.20.102` |
| Packet Analyzer | Wireshark |
| Transport Protocol | UDP |
| Destination Port | `9999` |

## 3. Lab Setup

A UDP listener was started on Ubuntu Server:

```bash
nc -u -l 9999
```

From Kali Linux, a UDP message was sent:

```bash
echo "NetSentinel UDP Test" | nc -u -w 2 192.168.20.102 9999
```

Wireshark captured the generated network traffic.

## 4. UDP Packet Analysis

The captured UDP packet showed:

- Source IP: `192.168.20.101`
- Destination IP: `192.168.20.102`
- Destination port: `9999`
- Transport protocol: UDP
- Payload: `NetSentinel UDP Test`

Unlike TCP, UDP does not establish a connection through a three-way handshake.

UDP also does not provide built-in acknowledgments or guaranteed delivery.

## 5. Wireshark Display Filter

To isolate the UDP test traffic:

```text
udp.port == 9999
```

To display all UDP packets:

```text
udp
```

## 6. Security Relevance

UDP traffic analysis is useful for investigating:

- DNS traffic.
- Unexpected UDP communication.
- Unusual destination ports.
- Potential UDP-based scanning.
- Suspicious or unexpected datagrams.

UDP is used by many legitimate services. A UDP packet alone does not indicate malicious activity; context and further investigation are required.

## 7. TCP vs UDP Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Handshake | Three-way handshake | No TCP-style handshake |
| Reliability | Provides reliable delivery mechanisms | No built-in delivery guarantee |
| Acknowledgments | Supported | Not built in |
| Data unit | Segment | Datagram |
| Example | HTTP | DNS (commonly) |

## 8. Conclusion

This experiment demonstrated how UDP datagrams can be transmitted between two hosts without a TCP-style connection establishment process.

The captured traffic helped reinforce the differences between TCP and UDP and demonstrated how Wireshark can be used to inspect transport-layer communication.

## 9. Evidence

See the screenshot in the `Screenshots` directory.

- `Screenshots/Lab02_UDP_Analysis.png`

**Note:** The original PCAPNG capture is retained locally and is not included in this public repository.