# Day 13 – SSL/TLS Certificate Analysis

## 1. Objective

To investigate digital certificates using Wireshark and understand certificate issuers, subjects, validity periods, Subject Alternative Names (SAN), and signature algorithms.

## 2. Tools Used

- Wireshark
- Windows 11
- Web browser

## 3. Certificate Identification

Wireshark filter used:

```wireshark
tls.handshake.type == 11
```

Result:
- Certificate handshake packets found: 2

The inspected certificate belonged to `edge.microsoft.com`.

## 4. Certificate Issuer Analysis

| Field | Observation |
|---|---|
| Country | US |
| Organization | Microsoft |
| Common Name | Microsoft TLS G2 RSA |

The certificate issuer was identified as Microsoft TLS G2 RSA.

## 5. Certificate Subject Analysis

| Field | Observation |
|---|---|
| Organization | Microsoft Corporation |
| Common Name (CN) | edge.microsoft.com |

The subject identifies the domain `edge.microsoft.com`.

## 6. Certificate Validity

| Field | Date and Time (UTC) |
|---|---|
| Not Before | 2026-11-27 10:47:55 |
| Not After | 2027-03-07 09:47:55 |

The certificate was within its validity period on 1 December 2026.

## 7. Subject Alternative Name (SAN)

Extension identified:

`2.5.29.17 (id-ce-subjectAltName)`

Observed DNS name:

`edge.microsoft.com`

The SAN extension identifies the hostname covered by the certificate.

## 8. Certificate Signature Algorithm

| Field | Observation |
|---|---|
| Algorithm | sha384WithRSAEncryption |
| Algorithm OID | 1.2.840.113549.1.1.12 |

The certificate uses SHA384 with RSA for its signature algorithm.

## 9. Wireshark Filter Used

```wireshark
tls.handshake.type == 11
```

This filter displays TLS Certificate handshake messages.

## 10. Security Analysis

The inspected certificate contained the following information:

- Issuer identified as Microsoft TLS G2 RSA.
- Subject identified as Microsoft Corporation.
- Common Name was `edge.microsoft.com`.
- SAN included `edge.microsoft.com`.
- Certificate was within its validity period.
- Signature algorithm was SHA384 with RSA Encryption.

No certificate-related security issue was identified from the fields inspected.

Note: Full certificate-chain validation was not performed.

## 11. Conclusion

Completed SSL/TLS certificate analysis using Wireshark.

Skills practised:

1. Identifying TLS Certificate handshake messages.
2. Inspecting certificate issuers.
3. Understanding certificate subjects.
4. Checking certificate validity dates.
5. Identifying Subject Alternative Names.
6. Understanding certificate signature algorithms.

**Final Assessment:** The inspected certificate contained Microsoft-associated identity information and was within its validity period. No confirmed certificate security issue was identified.

**Project:** SOC Threat Detection & Security Monitoring Lab

**Day:** 13 – Completed
