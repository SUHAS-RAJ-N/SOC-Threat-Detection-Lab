# Day 2 – Windows Failed Login Investigation

## Objective
Investigate failed Windows login attempts using Event Viewer.

## Tools Used
- Windows Event Viewer
- Windows 11

## Event Investigated
4625 – Failed Logon

## Observed Findings
- Subject Account: SUHAS$
- Logon Type: 2
- Target Account: Not provided
- Failure Reason: Unknown user name or bad password
- Status: 0xC000006D
- Sub Status: 0xC000006A
- Caller Process ID: 0x207c
- Caller Process: AsusSoftwareManager.exe
- Authentication Package: Negotiate
- Source Network Address: Not recorded

## SOC Analyst Analysis

Event ID 4625 records a failed logon attempt.

Logon Type 2 represents an interactive logon.

The status and sub-status codes indicate a logon failure caused by an incorrect password.

The calling process was identified as AsusSoftwareManager.exe. Further verification is required to establish whether this activity is legitimate.

No source network address was recorded in this event.

A single failed login does not establish malicious activity.

## Conclusion
Successfully investigated a Windows failed logon event and examined its failure codes, process information and authentication details.
