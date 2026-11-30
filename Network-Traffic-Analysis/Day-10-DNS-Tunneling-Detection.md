# Day 10 – DNS Tunneling Detection Basics

## Objective
Investigate DNS traffic using Wireshark to identify potential DNS tunneling indicators, including unusually long domain names, repeated queries, and TXT records.

## Tools Used
- Wireshark
- Windows 11

## 1. DNS Query Analysis

Display filter:

`dns.flags.response == 0`

Observed DNS queries: **395**

Multiple domain names were observed in the capture.

## 2. Long Domain Investigation

Display filter:

`dns.qry.name.len > 50`

Observed packets: **0**

No DNS query names longer than 50 characters were identified.

## 3. Repeated Domain Investigation

The following domain was investigated:

`dwapa7eo0o8l3.cloudfront.net`

Display filter:

`dns.qry.name contains "dwapa7eo0o8l3"`

Observed packets: **6**

Another investigation:

`dns.qry.name contains "webex"`

Observed packets: **24**

Multiple domains and repeated DNS queries were observed.

## 4. DNS TXT Record Investigation

Display filter:

`dns.qry.type == 16`

Observed packets: **0**

No DNS TXT queries were identified in the capture.

## 5. DNS Traffic Observations

| Investigation | Result |
|---|---:|
| Total DNS queries | 395 |
| CloudFront matching packets | 6 |
| Webex matching packets | 24 |
| DNS TXT queries | 0 |
| DNS names longer than 50 characters | 0 |
| Multiple domains observed | Yes |
| Repeated queries observed | Yes |

## 6. SOC Analysis

During the investigation:

1. Multiple DNS domains were observed.
2. Repeated DNS queries were identified.
3. No TXT queries were found.
4. No unusually long DNS query names were detected.
5. No clear evidence of DNS tunneling was established.

Repeated DNS queries can result from normal application activity, automatic service communication, or DNS retries.

The presence of CloudFront and Webex domains does not automatically indicate suspicious activity.

## Conclusion

Completed a basic DNS tunneling detection investigation using Wireshark.

Skills practiced:
- DNS traffic analysis
- Identifying repeated DNS queries
- Checking DNS TXT records
- Investigating unusually long domain names
- Recognizing potential DNS tunneling indicators

Note: This was a basic investigation using one network capture. The absence of these indicators does not completely rule out DNS tunneling.
