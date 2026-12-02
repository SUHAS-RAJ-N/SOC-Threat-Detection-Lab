# Day 16 – Network Threat Detection

## Objective
To investigate network connections, TCP ports, DNS errors, and retransmissions using Wireshark and identify potentially unusual network activity.

## Tools Used
- Wireshark
- Windows 11
- Wi-Fi network interface

## 1. TCP Connection Investigation

**Filter:**
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Total TCP SYN packets: **262**

These packets represent initial TCP connection requests. The count may include retransmissions and does not necessarily represent unique connections.

## 2. HTTPS Connection Investigation

**Filter:**
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.dstport == 443
```

HTTPS connection attempts: **255**

Most observed initial TCP connection requests targeted port 443, commonly used for HTTPS.

## 3. Other Destination Port Investigation

**Filter:**
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.dstport != 443
```

Other connection attempts: **7**

Identified destination ports:

| Port | Common Purpose |
|---|---|
| 80 | HTTP |
| 53 | DNS |
| 5222 | XMPP messaging and communication |

These ports have legitimate uses and are not automatically suspicious.

## 4. Port 5222 Investigation

**Filter:**
```wireshark
tcp.port == 5222
```

Total packets: **26**

Port 5222 is commonly associated with XMPP-based messaging services.

## 5. DNS Query Investigation

**Filter:**
```wireshark
dns.flags.response == 0
```

Total DNS queries: **527**

DNS queries help identify domain names that devices and applications attempt to resolve.

## 6. DNS Error Investigation

**Filter:**
```wireshark
dns.flags.response == 1 && dns.flags.rcode != 0
```

Total DNS error responses: **16**

One investigated domain:

`local.avast.com`

DNS Reply Code:

**NXDOMAIN (3) – No such name**

NXDOMAIN means the DNS server reported that the requested domain name could not be resolved.

The domain name suggests a possible association with Avast software, but the capture alone does not confirm which application generated the request.

## 7. Domain-Specific DNS Investigation

Domain:
`local.avast.com`

**Total matching DNS packets:** 16

DNS queries: **8**

DNS responses: **8**

The query and response counts were balanced in this capture.

## 8. TCP Retransmission Investigation

**Filter:**
```wireshark
tcp.analysis.retransmission
```

Total retransmission packets: **276**

TCP retransmissions can occur because of:
- Network congestion
- Packet loss
- Delayed acknowledgements
- Unstable network conditions

Retransmissions alone do not confirm malicious activity.

## Final Investigation Summary

| Investigation | Result |
|---|---:|
| TCP SYN packets | 262 |
| HTTPS connection attempts | 255 |
| Other connection attempts | 7 |
| TCP port 5222 packets | 26 |
| DNS queries | 527 |
| DNS error responses | 16 |
| `local.avast.com` packets | 16 |
| DNS queries for `local.avast.com` | 8 |
| DNS responses for `local.avast.com` | 8 |
| TCP retransmissions | 276 |

## Final Analysis

The investigation identified multiple network services, DNS errors involving `local.avast.com`, and TCP retransmissions.

Most initial TCP connection requests targeted HTTPS port 443.

The DNS server returned NXDOMAIN for `local.avast.com`. This may be related to an application-specific lookup, but further investigation would be required to establish its origin.

The 276 TCP retransmissions indicate network retransmission activity that may warrant further examination.

**No confirmed malicious activity was established from the available evidence.**

## Skills Practiced
- TCP connection analysis
- TCP SYN packet investigation
- Destination port identification
- DNS query and response analysis
- DNS error investigation
- NXDOMAIN interpretation
- TCP retransmission analysis
- Wireshark display filters

## Project Status

Day 16 – Completed

Project: SOC Threat Detection & Security Monitoring Lab
