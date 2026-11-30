# Day 9 – DNS Domain Investigation

## Objective
Investigate DNS queries and responses using Wireshark to identify requested domains and understand DNS lookup errors.

## Tools Used
- Wireshark
- Windows 11

## 1. DNS Query Analysis

Display filter:

`dns.flags.response == 0`

Observed DNS queries: **595**

## 2. DNS Response Analysis

Display filter:

`dns.flags.response == 1`

Observed DNS responses: **595**

## 3. Domain Names Identified

The following domains were observed in DNS queries:

| Domain | Observation |
|---|---|
| edge.microsoft.com | Microsoft-related service |
| linkedin.com | LinkedIn service |
| google.com | Google service |
| wikipedia.org | Wikipedia service |

These are commonly used internet services. Their presence alone does not indicate malicious activity.

## 4. DNS Error Investigation

Display filter:

`dns.flags.response == 1 && dns.flags.rcode != 0`

Observed DNS error responses: **1**

### Error Details

| Field | Observation |
|---|---|
| Domain name | _5222._https.web.whatsapp.com |
| Query type | HTTPS |
| DNS response | No such name |
| Response code | NXDOMAIN |
| DNS flags | 0x8183 |

## 5. NXDOMAIN Analysis

NXDOMAIN means Non-Existent Domain.

The DNS server returned NXDOMAIN because it could not find the requested DNS name.

Possible reasons include:
- The requested DNS name or record does not exist.
- An application requested an unavailable service record.
- A temporary DNS lookup issue occurred.

The observed query is WhatsApp-related. A single NXDOMAIN response does not establish malicious activity.

## 6. Verification

Display filter:

`dns.flags.response == 1 && dns.flags.rcode == 3`

Observed packets: **1**

This confirms that the single DNS error response was an NXDOMAIN response.

## Overall Analysis

1. Observed 595 DNS query packets.
2. Observed 595 DNS response packets.
3. Identified commonly used service domains.
4. Found one DNS error response.
5. Identified the error as NXDOMAIN.
6. No evidence of a DNS attack was established from the examined traffic.

## Conclusion

Completed a DNS domain investigation using Wireshark.

Practiced:
- DNS query analysis
- DNS response analysis
- Domain identification
- DNS response-code investigation
- NXDOMAIN analysis

Note: This investigation covers one network capture. The findings do not prove that all DNS traffic or domains are safe.
