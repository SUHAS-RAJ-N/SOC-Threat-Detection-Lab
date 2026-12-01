# Day 12 – HTTPS & TLS Traffic Analysis

## 1. Objective
To investigate HTTPS traffic, analyse TLS handshakes, inspect DNS resolution, and identify unfamiliar domains using Wireshark.

## 2. Tools Used
- Wireshark
- Windows 11
- Web browsers
- DNS and TLS display filters

## 3. Initial HTTPS Traffic Analysis

| Investigation | Result |
|---|---:|
| TCP port 443 packets | 14,125 |
| TLS Client Hello packets | 103 |
| TLS Server Hello packets | 97 |

Websites visited during the investigation:
- google.com
- wikipedia.org
- linkedin.com

## 4. TLS Server Name Indication (SNI)

Observed domains included:

- www.google.com
- www.wikipedia.org
- en.wikipedia.org
- www.linkedin.com
- static.licdn.com
- accounts.google.com
- edge.microsoft.com
- chatgpt.com
- assets.msn.com

These domains were observed in TLS Client Hello packets.

## 5. Unfamiliar Domain Investigation

During the investigation, the domain `net52.cc` was identified for further analysis.

### DNS Investigation

| Field | Observation |
|---|---|
| Domain | net52.cc |
| DNS packets | 6 |
| DNS queries | 3 |
| DNS responses | 3 |
| Query type | HTTPS |
| DNS response code | No error (0) |
| DNS class | IN |

### Resolved IPv4 Addresses

The DNS response contained two IPv4 addresses:

- 104.21.76.153
- 172.67.196.156

### IPv6 Traffic Investigation

| Field | Observation |
|---|---|
| Destination IPv6 | 2606:4700:3035::ac43:c49c |
| Matching IPv6 packets | 29 |
| TCP packets | 29 |
| Destination port | 443 |
| TCP RST packets | 0 |

The IPv4 address filter returned zero matching packets, while the IPv6 filter returned 29 packets.

## 6. TLS Handshake Analysis

Inspected packet details:

| Field | Observation |
|---|---|
| Client Hello | Frame 14476 |
| Server Hello | Frame 14481 |
| Negotiated TLS version | TLS 1.3 |
| Encrypted application data | Observed |
| Connection closure | FIN packets observed |

Note: An earlier packet view displayed TLS 1.0 (0x0301) as a version field. Detailed handshake analysis identified TLS 1.3 for the inspected connection.

## 7. Wireshark Filters Used

```wireshark
tcp.port == 443
```

```wireshark
tls.handshake.type == 1
```

```wireshark
tls.handshake.type == 2
```

```wireshark
tls.handshake.extensions_server_name
```

```wireshark
tls.handshake.extensions_server_name == "net52.cc"
```

```wireshark
dns.qry.name contains "net52.cc"
```

```wireshark
dns.qry.name contains "net52.cc" && dns.flags.response == 1
```

```wireshark
dns.qry.name contains "net52.cc" && dns.a
```

```wireshark
ipv6.addr == 2606:4700:3035::ac43:c49c
```

```wireshark
ipv6.addr == 2606:4700:3035::ac43:c49c && tcp
```

```wireshark
ipv6.addr == 2606:4700:3035::ac43:c49c && tcp.flags.reset == 1
```

## 8. Security Analysis

The investigation identified an unfamiliar domain, `net52.cc`, in DNS and TLS traffic.

Observations:
- DNS resolution completed successfully.
- Two IPv4 addresses were returned.
- IPv6 communication was observed.
- TCP communication used destination port 443.
- A TLS 1.3 handshake was observed.
- Encrypted application data was exchanged.
- No TCP reset packets were found for the inspected IPv6 destination.

The available evidence does not establish that the domain is malicious. Successful DNS resolution and TLS communication also do not establish that it is safe.

## 9. Conclusion

Completed HTTPS and TLS traffic analysis using Wireshark.

Practised:
- Identifying HTTPS traffic.
- Analysing TLS Client Hello and Server Hello packets.
- Inspecting SNI domains.
- Investigating DNS queries and responses.
- Identifying IPv4 and IPv6 addresses.
- Analysing TCP connections and TLS handshakes.
- Investigating unfamiliar domains without making unsupported security claims.

**Final Assessment:** No confirmed malicious activity was established from the available packet evidence. The domain `net52.cc` remains unverified and would require further investigation.

**Project:** SOC Threat Detection & Security Monitoring Lab  
**Day:** 12 – Completed
