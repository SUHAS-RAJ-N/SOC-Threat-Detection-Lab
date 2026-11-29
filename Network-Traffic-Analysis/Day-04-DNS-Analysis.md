
# Day 4 – DNS Traffic Analysis

## Objective
Analyze DNS traffic to understand domain name resolution.

## Tool Used
- Wireshark 4.6.10
- Windows 11

## Display Filter
dns

## Observed Findings
- Total packets captured: 1816
- DNS packets displayed: 110
- DNS queries: Observed
- DNS responses: Observed
- DNS server: 10.107.65.12
- Domains observed:
  - browser.events.data.msn.com
  - r.bing.com
  - r.msfstatic.com
- Query types: A, AAAA and HTTPS

## Analysis
DNS translates domain names into IP addresses.

The captured traffic included Microsoft and Bing-related domain lookups.

No clearly suspicious domain was identified in the examined packets.

## Conclusion
Successfully captured and analyzed DNS traffic using Wireshark. No obvious malicious DNS activity was identified in the examined results.
