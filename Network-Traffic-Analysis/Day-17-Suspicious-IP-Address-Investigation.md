# Day 17 – Suspicious IP Address Investigation

## Objective
To investigate destination IP addresses, identify associated domain names, examine DNS records, and analyze network communication using Wireshark.

## Tools Used
- Wireshark
- Windows 11
- Wi-Fi network interface

## 1. TCP Connection Investigation

**Filter:**
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Total TCP SYN packets: **110**

These packets represent initial TCP connection requests. They may include retransmissions and do not necessarily represent unique connections.

## 2. Destination IP Investigation

Identified destination IP:

`18.198.99.138`

**Filter:**
```wireshark
ip.addr == 18.198.99.138
```

Total matching packets: **101**

The IP address was observed communicating over the network.

## 3. Port Investigation

**Filter:**
```wireshark
ip.dst == 18.198.99.138 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Destination port: **443**

Port 443 is commonly used for HTTPS communication.

## 4. TLS Server Name Identification

**Filter:**
```wireshark
ip.addr == 18.198.99.138 && tls.handshake.type == 1
```

Observed TLS Server Name (SNI):

`analytics.avcdn.net`

This hostname appears to be associated with Avast-related services.

Further application-level investigation would be required to confirm which local process initiated the connection.

## 5. DNS Investigation

**Filter:**
```wireshark
dns.qry.name contains "avcdn.net"
```

Total matching packets: **4**

The DNS response contained:

- Reply Code: No error (0)
- Answer Records: 3
- Record Type: A (IPv4 Host Address)

Observed DNS answer hostname:

`cdip.cdippd.nortonalto.com`

Returned IPv4 addresses:

| No. | IP Address |
|---|---|
| 1 | `18.198.99.138` |
| 2 | `3.124.52.53` |
| 3 | `3.124.229.32` |

The hostname suggests a possible Norton-related service association. However, the relationship between the DNS hostname and TLS SNI was not independently verified.

## 6. Additional IP Address Investigation

Second IP:

`3.124.52.53`

Matching packets: **0**

Third IP:

`3.124.229.32`

Matching packets: **0**

These addresses appeared in DNS records, but no communication with them was observed in the capture.

## 7. TCP Retransmission Investigation

**Filter:**
```wireshark
ip.addr == 18.198.99.138 && tcp.analysis.retransmission
```

Total retransmission packets: **2**

TCP retransmissions can occur because of packet loss, congestion, or delayed acknowledgements.

Two retransmissions alone do not indicate malicious activity.

## Final Investigation Summary

| Investigation | Result |
|---|---|
| TCP SYN packets | 110 |
| Investigated IP | `18.198.99.138` |
| Matching packets | 101 |
| Destination port | 443 |
| TLS SNI | `analytics.avcdn.net` |
| DNS matching packets | 4 |
| DNS response code | No error (0) |
| DNS A records | 3 |
| Second IP matching packets | 0 |
| Third IP matching packets | 0 |
| TCP retransmissions | 2 |

## Final Analysis

The investigation identified HTTPS communication with `18.198.99.138`, associated with the TLS Server Name `analytics.avcdn.net`.

The DNS response returned three IPv4 addresses. Two additional addresses were not observed communicating during the capture.

The observed hostname may be associated with security software services. However, the exact application responsible for the connection was not confirmed.

No confirmed malicious activity was established from the available evidence.

## Skills Practiced

- Destination IP address investigation
- TCP SYN analysis
- HTTPS port identification
- TLS Server Name Indication (SNI) analysis
- DNS A record investigation
- DNS response interpretation
- TCP retransmission analysis
- Network traffic investigation using Wireshark

## Project Status

Day 17 – Completed

Project: SOC Threat Detection & Security Monitoring Lab
