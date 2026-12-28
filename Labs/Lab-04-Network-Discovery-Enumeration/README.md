# Lab 04 — Network Discovery and Enumeration

## 1. Overview

This lab focuses on network discovery and enumeration within the isolated NetSentinel virtual lab environment.

The objective was to identify active network devices, discover exposed TCP ports, identify running services, and investigate the security characteristics of the pfSense firewall management interface.

The investigation was performed from Kali Linux against the lab network.

## 2. Objectives

- Identify active hosts within the lab network.
- Perform TCP SYN port scanning.
- Identify running services and service versions.
- Examine HTTP and HTTPS response headers.
- Inspect the TLS certificate used by the pfSense management interface.
- Identify potential security considerations from a defensive security perspective.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Attacker/Analysis Machine | Kali Linux |
| Firewall | pfSense |
| Virtualization | VMware Workstation |
| Network | 192.168.20.0/24 |
| Kali IP Address | 192.168.20.150 |
| pfSense LAN IP | 192.168.20.1 |
| Host Network Address | 192.168.20.254 |

### Tools Used

- Nmap 7.95
- OpenSSL
- cURL
- Kali Linux
- pfSense

## 4. Network Host Discovery

### Command

```bash
sudo nmap -sn 192.168.20.0/24
```

### Results

Nmap scanned 256 IP addresses and identified three active hosts.

| IP Address | Identified Device | Status |
|---|---|---|
| 192.168.20.1 | pfSense Firewall | Active |
| 192.168.20.150 | Kali Linux | Active |
| 192.168.20.254 | VMware-associated host | Active |

### Observation

The host discovery scan successfully identified the active devices responding within the isolated lab network.

## 5. TCP SYN Port Scanning

### Command

```bash
sudo nmap -sS 192.168.20.1
```

### Results

The scan identified five open TCP ports.

| Port | Service Label | State |
|---|---|---|
| 53/tcp | Domain (DNS) | Open |
| 80/tcp | HTTP | Open |
| 443/tcp | HTTPS | Open |
| 8080/tcp | HTTP Proxy | Open |
| 8443/tcp | HTTPS Alternate | Open |

Additionally, 995 TCP ports were reported as filtered.

### Observation

The pfSense firewall exposed DNS and web-related services on its LAN interface. The filtered ports did not provide sufficient responses for Nmap to determine whether they were open or closed.

## 6. Service Version Detection

### Command

```bash
sudo nmap -sV -p 53,80,443,8080,8443 192.168.20.1
```

### Results

| Port | Detected Service | Identified Software |
|---|---|---|
| 53/tcp | DNS | Unbound |
| 80/tcp | HTTP | nginx |
| 443/tcp | HTTPS | nginx |
| 8080/tcp | HTTP | Golang net/http server |
| 8443/tcp | HTTPS | Golang net/http server |

The service detection output also revealed the Netgate Nexus web interface on port 8443.

### Observation

Nmap identified the underlying services on the firewall. However, it could not confidently identify the exact application associated with both Go HTTP service fingerprints.

## 7. HTTP and HTTPS Header Analysis

### HTTP Request

```bash
curl -I http://192.168.20.1
```

### Result

The HTTP interface returned:

- HTTP status: 301 Moved Permanently
- Server: nginx
- Redirect destination: HTTPS
- X-Frame-Options: SAMEORIGIN

### HTTPS Request

```bash
curl -k -I https://192.168.20.1
```

### Security-Relevant Headers

| Header | Observation |
|---|---|
| Strict-Transport-Security | HTTPS enforcement policy |
| X-Frame-Options | SAMEORIGIN |
| X-Content-Type-Options | nosniff |
| Secure Cookie Attribute | Present |
| HttpOnly Cookie Attribute | Present |
| SameSite Cookie Attribute | Strict |

### Observation

The firewall redirects HTTP requests to HTTPS and provides several security-related response headers.

The session cookie also includes Secure, HttpOnly, and SameSite=Strict attributes.

The `-k` option was used to bypass certificate verification during this local investigation.

## 8. TLS Certificate Investigation

### Command

```bash
openssl s_client -connect 192.168.20.1:443 -servername firewall.homelab.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

### Results

| Certificate Attribute | Result |
|---|---|
| Organization | Netgate |
| Common Name | pfSense-6b30a2be513cf |
| Issuer | Netgate pfSense GUI default Self-Signed Certificate |
| Certificate Type | Self-signed |
| Valid From | December 27, 2026 |
| Expiration Date | July 15, 2027 |

### Observation

The pfSense management interface uses a self-signed TLS certificate.

Although HTTPS provides encryption, a self-signed certificate is not automatically trusted by client systems. Certificate trust and server identity should be properly managed in production environments.

## 9. Security Observations and Recommendations

The investigation produced the following defensive security observations:

1. **Network Visibility:** Host discovery identified active devices within the lab network.
2. **Exposed Services:** Five TCP ports were found open on the pfSense LAN interface.
3. **Service Identification:** Unbound, nginx, and Go-based HTTP services were identified.
4. **HTTP Redirection:** HTTP requests were redirected to HTTPS.
5. **Security Headers:** Several useful security-related HTTP response headers were present.
6. **Certificate Trust:** The management interface uses a self-signed TLS certificate.

### Recommendations

- Restrict firewall management access to trusted administrative systems.
- Review exposed services and disable unnecessary services where appropriate.
- Use trusted TLS certificates in production environments.
- Regularly review firewall rules and management access policies.
- Perform periodic network discovery and service audits.

## 10. Screenshots and Evidence

The following screenshots document the practical investigation:

| Screenshot | Description |
|---|---|
| Host-Discovery-Scan.png | Active host discovery results |
| Port-Scan-Results.png | Open TCP port identification |
| Service-Detection.png | Service and version detection |
| HTTP-HTTPS-Header-Analysis.png | HTTP and HTTPS response headers |
| TLS-Certificate-Analysis.png | TLS certificate investigation |

## 11. Conclusion

Lab 04 successfully demonstrated practical network discovery, TCP port scanning, service identification, HTTP/HTTPS investigation, and TLS certificate inspection within the NetSentinel virtual lab environment.

The investigation provided practical experience in identifying exposed network services and evaluating basic security configurations from a defensive security perspective.

This lab establishes a foundation for further network security assessment, firewall management, and security monitoring activities in subsequent NetSentinel phases.

**Project:** NetSentinel — Enterprise Network Threat Monitoring & Intrusion Detection Lab

**Phase:** Phase 2 — Network Security and Firewall Management

**Lab Status:** Completed