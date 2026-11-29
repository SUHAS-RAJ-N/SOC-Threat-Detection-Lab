# Day 2 – Windows Failed Login Investigation

## Objective
Investigate failed Windows login attempts using Event Viewer.

## Tool Used
- Windows Event Viewer
- Windows 11

## Event ID Investigated
4625 – Failed Logon

## Observed Findings
- Account Name: suhas
- Logon Type: 2
- Failure Reason: Unknown user name or bad password
- Source Network Address: -

## Analysis
Event ID 4625 records a failed logon attempt.

Logon Type 2 represents an interactive logon, typically at the local computer.

The failure reason indicates that the username was unknown or the password was incorrect.

The source network address was not recorded in this event.

## Conclusion
Successfully located and examined a Windows failed logon event. A single failed login does not establish malicious activity.
