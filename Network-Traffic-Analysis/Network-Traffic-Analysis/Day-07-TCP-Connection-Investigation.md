# Day 7 – TCP Connection Investigation

## Objective
Investigate TCP client-server communication using Wireshark and understand connection establishment, HTTP data exchange, and connection termination.

## Tools Used
- Wireshark
- Windows 11

## Investigation Performed

Used Wireshark to inspect an HTTP connection and followed the TCP stream.

## Connection Details

| Field | Observation |
|---|---|
| Client IP | 10.107.65.162 |
| Server IP | 23.193.56.10 |
| Client Port | 61659 |
| Server Port | 80 |
| Protocol | TCP |
| Application Protocol | HTTP |

## 1. TCP Three-Way Handshake

Observed the following packets:

| Packet | TCP Flags | Description |
|---|---|---|
| 2215 | SYN | Client initiated the connection |
| 2227 | SYN, ACK | Server acknowledged the request |
| 2228 | ACK | Client completed the handshake |

The TCP three-way handshake was successfully observed.

## 2. HTTP Communication

- Packet 2229: HTTP GET request.
- Requested resource: `/ncc.txt`
- Host: `ncc.avast.com`
- User-Agent: Avast NCC
- Packet 2241: HTTP 200 OK response.
- Response content: Network Connectivity Check.

## 3. TCP Connection Termination

| Packet | TCP Flags | Description |
|---|---|---|
| 2242 | FIN, ACK | Client initiated connection closure |
| 2252 | FIN, ACK | Server sent its FIN |
| 2260 | ACK | Client acknowledged the closure |

The captured packets show
