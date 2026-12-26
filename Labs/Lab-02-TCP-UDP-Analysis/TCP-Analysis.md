# TCP Traffic Analysis

## 1. Objective

The objective of this experiment was to understand how TCP establishes a connection between two hosts and how HTTP communication takes place over TCP.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker/Test Machine | Kali Linux |
| Kali IP Address | `192.168.20.101` |
| Server Machine | Ubuntu Server |
| Ubuntu IP Address | `192.168.20.102` |
| Packet Analyzer | Wireshark |
| Application Protocol | HTTP |
| Server Port | `8080` |

## 3. Lab Setup

A Python HTTP server was started on Ubuntu Server:

```bash
python3 -m http.server 8080 --bind 192.168.20.102
```

From Kali Linux, an HTTP request was generated:

```bash
curl http://192.168.20.102:8080
```

Wireshark was used to capture and inspect the network traffic.

## 4. TCP Three-Way Handshake

The TCP connection establishment process consists of three packets:

### Step 1: SYN

Kali Linux sends a SYN packet to initiate a TCP connection.

- Source: `192.168.20.101`
- Destination: `192.168.20.102`
- Destination port: `8080`
- TCP flag: SYN

### Step 2: SYN-ACK

Ubuntu Server responds with SYN-ACK, indicating that it received the connection request and is willing to establish the connection.

- Source port: `8080`
- Destination port: Client's ephemeral port
- TCP flags: SYN, ACK

### Step 3: ACK

Kali Linux sends the final ACK packet, completing the TCP three-way handshake.

- TCP flag: ACK

The connection is now established.

## 5. Wireshark Display Filter

To isolate the TCP session:

```text
tcp.port == 8080
```

To identify individual handshake packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

```text
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

## 6. HTTP Traffic Analysis

After establishing the TCP connection, Kali Linux sent an HTTP GET request:

```http
GET / HTTP/1.1
```

Ubuntu Server returned an HTTP response.

This demonstrated that HTTP application data was transmitted over an established TCP connection.

Display filter:

```text
http
```

## 7. Security Relevance

TCP traffic analysis is useful for identifying:

- Unusual connection attempts.
- Repeated SYN requests.
- TCP connection failures.
- Unexpected service connections.
- Suspicious connection patterns.

A large number of SYN requests may indicate a possible SYN flood or scanning activity, but further investigation is necessary before classifying traffic as malicious.

## 8. Conclusion

This experiment demonstrated TCP connection establishment through the SYN, SYN-ACK, and ACK sequence. It also showed how HTTP requests and responses are carried over TCP.

Understanding TCP behavior is an important skill for network monitoring, intrusion detection, and SOC investigations.

## 9. Evidence

See the screenshots in the `Screenshots` directory.

- `Screenshots/Lab02_TCP_Handshake.png`
- `Screenshots/Lab02_HTTP_Analysis.png`

**Note:** The original PCAPNG capture is retained locally and is not included in this public repository.