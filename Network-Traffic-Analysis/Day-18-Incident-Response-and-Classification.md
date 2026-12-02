# Day 18 – Incident Response & Classification

## Objective

To understand how SOC Analysts identify security incidents, classify their severity, investigate alerts, and follow incident response procedures.

## Topics Covered

- Security incident identification
- Incident severity classification
- Brute-force login investigation
- Malware detection
- Incident containment
- Incident escalation
- Incident response lifecycle

## 1. Incident Severity Classification

Studied four severity levels:

| Severity | Description |
|---|---|
| Low | Minor suspicious activity with limited risk |
| Medium | Potential security concern requiring investigation |
| High | Likely security incident requiring urgent attention |
| Critical | Severe incident with major security or business impact |

## 2. Brute-Force Login Scenario

### Scenario

- 15 failed login attempts within 2 minutes.
- One successful login immediately afterward.
- Login from an unfamiliar IP address.

### Correct Classification

High Severity.

### Analysis

Multiple failed login attempts followed by a successful login from an unfamiliar IP address may indicate a brute-force attack followed by unauthorized access.

A SOC Analyst should investigate the login activity immediately.

## 3. Failed Login Scenario

### Scenario

- One failed login attempt.
- No successful login afterward.
- Login from the user's usual computer.
- No other suspicious activity.

### Correct Classification

Low Severity.

### Analysis

A single failed login attempt from a known device is generally low-risk activity. It should be monitored according to the organization's security procedures.

## 4. Malware Detection Scenario

### Scenario

- Antivirus detected a suspicious file.
- The file was successfully quarantined.
- No unusual network connections were observed.
- No evidence of data theft was found.

### Correct Classification

Medium Severity.

### Analysis

The threat appears to have been contained by antivirus software. However, further investigation is required to determine the file's origin and whether any system activity was affected.

## 5. Incident Response Lifecycle

Studied five important incident response activities:

| Step | Activity | Description |
|---|---|---|
| 1 | Identification | Detect and identify suspicious activity |
| 2 | Analysis | Investigate alerts and available evidence |
| 3 | Containment | Limit the spread and impact of the incident |
| 4 | Eradication | Remove the threat from affected systems |
| 5 | Recovery | Restore normal system operations |

Documentation and lessons learned are also important parts of incident response.

## 6. Malware Incident Containment

### Scenario

A SOC Analyst identifies malware on an employee's computer.

### Correct Action

Contain the affected system.

Possible actions include:
- Isolate the infected computer from the network.
- Block malicious connections.
- Prevent further unauthorized access.
- Preserve evidence for investigation.

Containment actions should follow organizational procedures.

## 7. Suspicious Login Investigation

### Scenario

- Multiple failed login attempts.
- Attempts from an unfamiliar IP address.
- No successful login.
- Activity stopped automatically.

### Correct Action

Investigate the source IP and review login logs.

Important Windows Security Event IDs:

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

The analyst should compare timestamps, account details, source information, and related events.

## 8. Compromised Account Scenario

### Scenario

An attacker successfully accessed an employee's account and confidential company information.

### Correct Action

Report and escalate the incident, then coordinate containment.

Important actions:
- Notify the incident response team.
- Restrict or disable compromised account access as appropriate.
- Preserve security logs and evidence.
- Investigate the scope of unauthorized access.
- Document the incident.

## Skills Practiced

- Incident severity classification
- Security alert investigation
- Brute-force attack awareness
- Malware incident handling
- Incident response lifecycle
- Containment and escalation
- Windows Security Event ID identification

## Final Conclusion

This exercise introduced the basic responsibilities of a SOC Analyst during security incident investigation and response.

It demonstrated how to classify alerts, examine suspicious login activity, understand malware detection, and identify appropriate containment and escalation actions.

All scenarios in this exercise were hypothetical training examples. No actual security incident was detected or handled during this exercise.

## Project Status

Day 18 – Completed

Project: SOC Threat Detection & Security Monitoring Lab
