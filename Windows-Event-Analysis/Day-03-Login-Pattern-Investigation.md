# Day 3 – Windows Login Pattern Investigation

## Objective
Review Windows login events to identify possible suspicious login patterns.

## Tool Used
- Windows Event Viewer
- Windows 11

## Events Investigated
- Event ID 4624 – Successful Logon
- Event ID 4625 – Failed Logon

## Observed Findings
- Number of Event ID 4625 entries: 0
- Same account name across failed attempts: Not applicable
- Successful login after failures: Not observed
- Timestamps close together: Not applicable

## Analysis
No Event ID 4625 entries were found in the examined results.

Therefore, there was no failed-login pattern to investigate in this search.

No brute-force pattern was observed in the examined results. This does not prove that the system has never experienced suspicious login activity.

## Conclusion
Completed a basic Windows login pattern investigation using Event Viewer.
