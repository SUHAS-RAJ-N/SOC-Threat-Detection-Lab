# Day 14 – TLS Handshake & Connection Analysis

## 1. Objective

To analyse TCP connections and TLS handshakes using Wireshark and understand how secure HTTPS communication is established and terminated.

## 2. Tools Used

- Wireshark
- Windows 11
- Web browser

## 3. Websites Visited

- https://www.google.com
- https://www.wikipedia.org
- https://www.linkedin.com

## 4. TCP Handshake Analysis

Wireshark filters used:

```wireshark
tcp.flags.syn == 1
```

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

```wireshark
tcp.flags.syn == 0 && tcp.flags.ack == 1 && tcp.len == 0
```

Results:

| Packet Type | Count |
|---|---:|
| TCP SYN | 78 |
| TCP SYN-ACK | 41 |
| TCP ACK (without payload) | 3,387 |

Analysis:

SYN packets initiate TCP connections. SYN-ACK packets are responses from servers. ACK packets acknowledge received data or connection-control messages.

The difference between SYN and SYN-ACK counts does not automatically indicate suspicious activity.

## 5. TLS Handshake Analysis

Wireshark filters used:

```wireshark
tls.handshake.type == 1
```

```wireshark
tls.handshake.type == 2
```

Results:

| TLS Message | Count |
|---|---:|
| Client Hello | 35 |
| Server Hello | 31 |

Analysis:

Client Hello messages initiate TLS handshakes. Server Hello messages are sent by servers in response.

The difference of four messages may indicate incomplete handshakes or capture timing differences. It is not automatically suspicious.

## 6. Encrypted Application Data

Filter used:

```wireshark
tls.app_data
```

Result:

- TLS Application Data packets: 2,247

Analysis:

TLS Application Data represents encrypted communication between clients and servers. The contents are not readable without appropriate decryption.

## 7. TLS Alert Analysis

Filter used:

```wireshark
tls.record.content_type == 21
```

Result:

- TLS Alert packets: 0

No TLS Alert records were observed in this capture.

## 8. TCP Connection Termination

Filters used:

```wireshark
tcp.flags.fin == 1
```

```wireshark
tcp.flags.reset == 1
```

Results:

| Packet Type | Count |
|---|---:|
| TCP FIN | 30 |
| TCP RST | 9 |

Analysis:

FIN packets indicate graceful TCP connection termination.

RST packets indicate connections that were reset rather than closed normally.

The inspected RST packets included resets sent by both the local computer and remote servers.

## 9. TCP Retransmission Analysis

Filters used:

```wireshark
tcp.analysis.retransmission
```

```wireshark
tcp.analysis.fast_retransmission
```

Results:

| Investigation | Count |
|---|---:|
| TCP Retransmissions | 63 |
| TCP Fast Retransmissions | 0 |

Analysis:

TCP retransmissions occur when TCP segments need to be sent again.

Possible causes include:
- Network congestion.
- Wi-Fi interference.
- Packet loss.
- Delayed acknowledgements.

The 63 retransmissions deserve attention but do not independently establish malicious activity.

## 10. Complete Investigation Summary

| Investigation | Result |
|---|---:|
| TCP SYN | 78 |
| TCP SYN-ACK | 41 |
| TCP ACK | 3,387 |
| TLS Client Hello | 35 |
| TLS Server Hello | 31 |
| TLS Application Data | 2,247 |
| TLS Alert | 0 |
| TCP FIN | 30 |
| TCP RST | 9 |
| TCP Retransmissions | 63 |
| TCP Fast Retransmissions | 0 |

## 11. Security Analysis

The captured traffic showed normal TCP and TLS communication patterns, along with some connection resets and retransmissions.

Observations:
- TCP connection attempts were detected.
