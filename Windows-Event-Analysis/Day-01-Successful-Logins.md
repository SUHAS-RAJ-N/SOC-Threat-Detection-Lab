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

## Analysis
Logon Type 5 represents a service logon. SYSTEM is a built-in Windows account. The services.exe process is associated with Windows Service Control Manager.

The observed details are consistent with a Windows service logon. Additional context would be required to determine whether an event is suspicious.

## Conclusion
Successfully located and examined Windows Event ID 4624 using Event Viewer.
