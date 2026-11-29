# Day 8 – Suspicious Network Connection Analysis

## Objective
Analyze network connections using Wireshark to identify unusual ports, TCP connection behavior, resets, and DNS activity.

## Tools Used
- Wireshark
- Windows 11

## 1. TCP Connection Analysis

Display filter:
`tcp.flags.syn == 1 && tcp.flags.ack == 0`

Observed TCP SYN packets: 50

These packets represent TCP connection initiation attempts.

## 2. Destination Port Analysis

Display filter:
`tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.dstport != 443`

Observed packets: 0

All 50 observed TCP SYN packets used destination port 443, commonly associated with HTTPS traffic.

## 3. TCP SYN-ACK Analysis

Display filter:
`tcp.flags.syn == 1 && tcp.flags.ack == 1`

Observed packets: 50

SYN-ACK packets indicate server responses to TCP connection initiation attempts.

Note: Equal SYN and SYN-ACK counts do not prove that every connection was successfully established. Individual connections must be correlated.

## 4. TCP Reset Analysis

Display filter:
`tcp.flags.reset == 1`

Observed TCP RST packets: 34

Most frequently observed source port: 443

One inspected packet:

| Field | Value |
|---|---|
| Source Port | 443 |
| Destination Port | 57562 |
| Destination IPv6 | 2409:40f2:1003:3a0d:7594:4b19:7920:58d7 |

RST packets indicate TCP connection resets. They do not automatically indicate malicious activity.

## 5. TCP FIN Analysis

Display filter:
`tcp.flags.fin == 1`

Observed TCP FIN packets: 67

FIN packets are used for orderly TCP connection termination.

## 6. DNS Traffic Analysis

Total DNS packets: 358

DNS query filter:
`dns.flags.response == 0`

Observed DNS queries: 183

DNS response filter:
`dns.flags.response == 1`

Observed DNS responses: 175

DNS error response filter:
`dns.flags.response == 1 && dns.flags.rcode != 0`

Observed DNS error responses: 0

No DNS error responses were identified in the examined capture.

## Overall Analysis

1. Observed 50 TCP connection initiation packets.
2. All observed TCP SYN packets used destination port 443.
3. Observed 50 SYN-ACK packets.
4. Identified 34 TCP reset packets.
5. Observed 67 TCP FIN packets.
6. Identified 358 DNS packets, including 183 queries and 175 responses.
7. No DNS error responses were observed.

No obvious malicious activity was established from these observations.

## Conclusion

Completed a basic network connection investigation using Wireshark.

Practiced:
- TCP SYN and SYN-ACK analysis
- Destination port identification
- TCP RST and FIN analysis
- DNS query and response analysis
- Identifying potentially unusual network behavior

Note: This investigation covers one network capture. Packet counts alone cannot establish whether a connection is malicious or benign.
