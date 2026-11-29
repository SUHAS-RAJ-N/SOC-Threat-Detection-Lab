# Day 3 – Windows Login Pattern Investigation

## Objective
Investigate Windows security events to identify possible suspicious login patterns.

## Tools Used
- Windows Event Viewer
- Windows 11

## Events Investigated
- Event ID 4624 – Successful Logon
- Event ID 4625 – Failed Logon

## Observed Findings
- Total Event ID 4625 entries found: 3
- Failed login events were observed on November 19 and November 29.
- The failed login account name displayed as `-`.
- November 29 failed login time: 09:13:32.
- Failed login Logon Type: 2 (Interactive).
- A successful Event ID 4624 was also observed at 09:13:32.
- Successful login Logon Type: 5 (Service).
- Successful login New Logon Account: SYSTEM.

## Analysis
The failed login event represents an unsuccessful interactive logon.

The successful login event represents a service logon under the SYSTEM account.

Although both events have the same timestamp, their logon types and account details are different. Therefore, there is insufficient evidence to confirm that the two events are related.

The three failed login events alone do not establish a brute-force attack.

## Conclusion
Completed a Windows login pattern investigation using Event Viewer. Practiced identifying failed and successful logons, comparing timestamps, examining logon types, and interpreting security events without making unsupported assumptions.

## Learning Outcome
- Windows Security Event IDs 4624 and 4625
- Interactive and service logon types
- Basic login pattern investigation
- Event correlation and evidence-based analysis
