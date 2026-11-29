# Day 1 – Windows Successful Login Investigation

## Objective
Investigate successful Windows login events using Event Viewer.

## Tool Used
- Windows Event Viewer
- Windows 11

## Event ID Investigated
4624 – Successful Logon

## Observed Findings
- Logon Type: 5
- Account Name: SYSTEM
- Process Name: C:\Windows\System32\services.exe
- Process ID: 0x500
- Audit Status: Success

## Detailed Observations

- Event ID: 4624
- Event Description: An account was successfully logged on.
- Subject Account: SUHAS$
- New Logon Account: SYSTEM
- Account Domain: NT AUTHORITY
- Logon Type: 5
- Process ID: 0x500
- Process Name: C:\Windows\System32\services.exe
- Logon Process: Advapi
- Authentication Package: Negotiate
- Elevated Token: Yes
- Source Network Address: Not recorded

## SOC Analyst Analysis

Event ID 4624 indicates a successful logon.

Logon Type 5 represents a service logon. The new logon account is SYSTEM, a built-in Windows account with extensive privileges.

The process services.exe is associated with Windows Service Control Manager.

The elevated token indicates that the session has an elevated security token.

No source IP address was recorded in this event, which is consistent with a local service logon.

The observed details are consistent with normal Windows service activity. Further event correlation would be required to determine whether the activity is legitimate.

## Conclusion

Successfully investigated a Windows successful logon event using Event Viewer. Identified the logon type, account details, process information and authentication package.
