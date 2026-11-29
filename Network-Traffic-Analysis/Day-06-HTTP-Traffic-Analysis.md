# Day 6 – HTTP Traffic Analysis

## Objective
Analyze HTTP traffic using Wireshark to understand HTTP requests, headers, and server responses.

## Tool Used
- Wireshark
- Windows 11

## Investigation Performed

Applied the following Wireshark display filters:

- `http`
- `http.request`

## Observed Findings

| Field | Observation |
|---|---|
| Total HTTP packets displayed | 6 |
| HTTP request packets | 3 |
| HTTP method observed | GET |
| Host | ncc.avast.com |
| User-Agent | Avast NCC |
| HTTP version | HTTP/1.1 |
| Response status code | 200 |
| Response phrase | OK |

## Analysis

1. Observed HTTP GET requests in the captured traffic.
2. Identified the host as `ncc.avast.com`.
3. The User-Agent field showed `Avast NCC`.
4. The inspected server response returned status code 200 OK.
5. The observed traffic appears consistent with Avast software communication.
6. No obvious malicious activity was identified in the examined packets.

## Conclusion

Completed a basic HTTP traffic investigation using Wireshark.

Practiced identifying HTTP methods, request headers, host information, User-Agent values, and response status codes.

Note: These findings apply only to the packets examined and do not prove that all network traffic is safe.
