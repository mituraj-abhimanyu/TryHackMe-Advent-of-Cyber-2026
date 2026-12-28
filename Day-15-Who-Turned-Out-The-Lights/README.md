# 🎄 Day 15 – Who Turned Out the Lights?

![Domain](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team-blue)
![Tool](https://img.shields.io/badge/Tool-Wireshark-darkblue)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-green)
![Day](https://img.shields.io/badge/Advent%20of%20Cyber-Day%2015-red)

## 📌 Room Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 15 |
| Room Name | Who Turned Out the Lights? |
| Difficulty | Beginner |
| Topic | Network Traffic Analysis |
| Focus Area | Network Forensics and Incident Investigation |
| Primary Tool | Wireshark |
| Learning Track | SOC Analyst / Blue Team |

**Room Link:** [Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)

## 📖 Overview

This room introduces network traffic analysis through a simulated security incident involving a power outage in Wareville.

The investigation focuses on examining recorded network communications to understand suspicious activity associated with the incident.

Wireshark is used to inspect network packets, identify relevant HTTP traffic, reconstruct client-server conversations, examine authentication headers, and recognize suspicious communication patterns.

## 🎯 Learning Objectives

- Understand network traffic and packet structures.
- Identify source and destination IP addresses.
- Understand common network protocols.
- Examine PCAP and PCAPNG files using Wireshark.
- Apply display filters to isolate relevant traffic.
- Reconstruct HTTP conversations.
- Understand insecure HTTP authentication.
- Identify suspicious User-Agent patterns.
- Develop foundational network forensic investigation skills.

## 📚 Topics Covered

### 1. Network Traffic Fundamentals

Network traffic refers to data exchanged between devices over a network.

Analyzing network communications helps security analysts understand system behavior, investigate incidents, and identify potentially malicious activity.

### 2. Network Packets

Packets are individual units of data transmitted across a network.

They contain information such as addressing details, protocol information, and portions of transmitted data.

### 3. IP Addresses

| Address Type | Description |
|---|---|
| Source IP | Address of the sending device |
| Destination IP | Address of the receiving device |

IP addresses help analysts identify communication endpoints and investigate relationships between systems.

### 4. Common Network Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Web communication |
| HTTPS | Encrypted web communication |
| DNS | Domain name resolution |
| TCP | Reliable data transmission |
| UDP | Connectionless data transmission |
| ICMP | Network diagnostics and control messages |

### 5. Packet Capture Files

Packet capture files store recorded network communications for later examination.

Common capture formats include:

- PCAP
- PCAPNG

These files support network troubleshooting, security monitoring, forensic investigations, and incident response.

## 🛠️ Introduction to Wireshark

Wireshark is an open-source network protocol analyzer used to inspect and analyze network traffic.

### Wireshark Interface

| Section | Purpose |
|---|---|
| Packet List | Displays captured packets |
| Packet Details | Displays protocol and header information |
| Packet Bytes | Displays raw packet data |
| Display Filter Bar | Isolates relevant packets |

### Important Packet Information

- Packet number
- Timestamp
- Source address
- Destination address
- Protocol
- Packet length
- Communication summary

## 🔎 Useful Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `http` | Display HTTP traffic |
| `dns` | Display DNS traffic |
| `tcp` | Display TCP traffic |
| `udp` | Display UDP traffic |
| `icmp` | Display ICMP traffic |
| `tls` | Display TLS traffic |
| `http.request` | Display HTTP requests |
| `http.response` | Display HTTP responses |
| `http.request.method == "GET"` | Display HTTP GET requests |
| `http.request.method == "POST"` | Display HTTP POST requests |
| `http.response.code == 401` | Identify unauthorized responses |
| `http.response.code == 200` | Identify successful HTTP responses |
| `http.user_agent` | Display packets containing User-Agent information |
| `http.authorization` | Display packets containing HTTP Authorization headers |
| `ip.addr == 192.0.2.10` | Filter traffic involving an example IP address |
| `tcp.port == 80` | Display TCP traffic involving port 80 |

These filters include both room-related concepts and additional defensive analysis references.

## 🧪 Practical Lab

### Lab Environment

| Component | Details |
|---|---|
| Platform | TryHackMe Virtual Machine |
| Analysis Tool | Wireshark |
| Training Capture | training.pcapng |
| Investigation Capture | blackout.pcapng |
| Investigation Type | Network Forensics |

### Phase 1 – Training Capture Analysis

The training capture provides an environment for developing basic packet inspection skills.

Investigation activities include:

- Opening the packet capture.
- Examining source and destination addresses.
- Identifying network protocols.
- Applying HTTP display filters.
- Reconstructing HTTP communications.
- Examining authentication-related traffic.

### Phase 2 – Blackout Investigation

The investigation capture contains network communications associated with the simulated power outage.

The analysis focuses on:

- Isolating relevant network communications.
- Examining HTTP requests and responses.
- Identifying unusual client signatures.
- Investigating authentication activity.
- Correlating network evidence with the reported incident.
- Reconstructing relevant communication sequences.

### Investigation Workflow

```text
Packet Capture
      |
      v
Traffic Inspection
      |
      v
Display Filtering
      |
      v
HTTP Stream Analysis
      |
      v
Suspicious Activity Identification
      |
      v
Evidence Correlation
      |
      v
Incident Documentation
```

## 🌐 HTTP Stream Analysis

Individual packets may contain only a portion of an application-level conversation.

Wireshark's stream-following functionality helps reconstruct communications between network endpoints.

This allows analysts to examine related requests and responses together and understand the context of suspicious activity.

## 🔐 HTTP Basic Authentication

HTTP Basic Authentication represents authentication information using Base64 encoding.

Base64 is an encoding mechanism, not an encryption algorithm.

When authentication information is transmitted through unencrypted HTTP, it may become exposed to anyone with appropriate access to the captured traffic.

### Security Recommendations

- Use HTTPS with properly configured TLS.
- Avoid transmitting credentials through unencrypted channels.
- Implement strong authentication mechanisms.
- Monitor abnormal authentication activity.
- Restrict access to administrative interfaces.

## 🕵️ User-Agent Analysis

A User-Agent header provides information about the client application making an HTTP request.

Security analysts can examine User-Agent values to identify:

- Unexpected client applications.
- Unusual automated requests.
- Repeated communication patterns.
- Potentially suspicious software behavior.

A suspicious User-Agent is an investigation lead rather than definitive proof of malicious activity because these values can be modified or spoofed.

## 🔍 SOC Analyst Perspective

Network traffic analysis is an important capability for Security Operations Center teams.

A SOC Analyst can use network evidence to investigate:

- Suspicious HTTP communications.
- Unauthorized access attempts.
- Unexpected administrative requests.
- Potential credential exposure.
- Unusual external connections.
- Abnormal client behavior.
- Potential command-and-control activity.
- Possible data exfiltration.

## 🚨 Potential Indicators of Compromise (IOCs)

| Indicator | Potential Security Concern |
|---|---|
| Suspicious source IP | Potential unauthorized communication |
| Unusual User-Agent | Possible automated or malicious client |
| Unexpected HTTP requests | Potential unauthorized application activity |
| Repeated authentication failures | Possible credential attacks |
| Unencrypted authentication | Potential credential exposure |
| Unusual destination | Possible malicious communication |
| Unexpected administrative activity | Potential unauthorized system modification |

These indicators require validation and correlation with other security evidence.

## 📋 Incident Investigation Framework

| Investigation Area | Evidence to Examine |
|---|---|
| Communication endpoints | Source and destination IP addresses |
| Timeline | Packet timestamps |
| Application activity | HTTP requests and responses |
| Authentication | Relevant authentication events |
| Client identification | User-Agent information |
| Incident impact | Application and system logs |
| Correlation | SIEM, firewall, IDS and endpoint telemetry |

## 🛡️ Incident Response Approach

1. Validate the reported security incident.
2. Preserve the original packet capture.
3. Identify affected systems.
4. Analyze relevant network traffic.
5. Correlate findings with available security logs.
6. Contain confirmed malicious activity.
7. Address potentially compromised credentials.
8. Recover affected services.
9. Document evidence, findings, and recommendations.

## 🎯 MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1078 | Valid Accounts |
| T1071.001 | Application Layer Protocol: Web Protocols |
| T1040 | Network Sniffing |
| T1489 | Service Stop |

These techniques are included as contextual references for related real-world threat behaviors. They do not represent confirmed detections from the practical lab.

## 🛡️ Defensive Security Recommendations

- Enforce encrypted network communication.
- Deploy network intrusion detection systems.
- Monitor sensitive administrative interfaces.
- Implement network segmentation.
- Restrict unnecessary network access.
- Monitor authentication and application logs.
- Apply least-privilege access controls.
- Integrate network telemetry with SIEM platforms.
- Maintain secure packet capture retention policies.

## 🛠️ Tools and Technologies

### Lab Technologies

- Wireshark
- PCAP / PCAPNG
- HTTP
- TCP/IP
- TryHackMe Virtual Machine

### Related SOC Technologies

- SIEM
- IDS / IPS
- Network Detection and Response (NDR)
- Firewall Logs
- Zeek
- Suricata
- TShark
- MITRE ATT&CK Framework

## 📈 Skills Developed

- Network Traffic Analysis
- Packet Inspection
- Wireshark Display Filtering
- HTTP Stream Analysis
- Network Forensics
- Authentication Traffic Analysis
- Suspicious Activity Identification
- Security Evidence Correlation
- Incident Investigation
- Blue Team Fundamentals

## 📸 Lab Screenshots

Sanitized screenshots of the practical investigation can be added to the Screenshots directory.

Sensitive credentials, challenge flags, and restricted answers must be excluded.

## 💡 Key Takeaways

- Network communications provide valuable security evidence.
- Packet captures support incident reconstruction.
- Display filters improve investigation efficiency.
- HTTP stream analysis provides communication context.
- Base64 encoding does not protect confidential information.
- Unencrypted authentication introduces security risks.
- Suspicious network indicators require further validation.
- Effective incident investigation requires evidence correlation.

## 📝 Personal Reflection

This learning session highlights the importance of network visibility in cybersecurity operations.

The investigation methodology provides a foundation for understanding how SOC analysts examine suspicious network activity, reconstruct communications, identify potential security incidents, and support incident response.

These concepts are directly relevant to my learning journey toward becoming a SOC Analyst.

## 📚 References

- [TryHackMe – Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---
<img width="1916" height="912" alt="image" src="https://github.com/user-attachments/assets/3e5225c9-7c2e-4470-87e8-7a7b2a810b53" />
<img width="1917" height="921" alt="image" src="https://github.com/user-attachments/assets/082865b0-070f-4809-8fb9-e211b7fcd1bd" />

**Learning Journey:** TryHackMe Advent of Cyber 2026

**Career Focus:** SOC Analyst | Blue Team | Cybersecurity

**Status:** Day 15 Documentation

> This documentation is intended for educational and defensive cybersecurity purposes. No challenge flags, credentials, or restricted challenge answers are included.
