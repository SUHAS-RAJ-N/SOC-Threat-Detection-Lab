# Day 11 – HTTP Traffic Analysis

## Objective
Analyze HTTP traffic using Wireshark to understand HTTP requests, response codes, client-server communication, and identify potential web traffic issues.

## Tools Used
- Wireshark
- Windows 11
- Browser
- Website: http://neverssl.com

## 1. HTTP Traffic Identification

Display filter:

`http`

Observed HTTP packets: **17**

## 2. HTTP Request Analysis

Display filter:

`http.request`

Observed HTTP requests: **9**

HTTP requests are messages sent from a client browser to a web server.

## 3. HTTP Method Analysis

### GET Requests

Display filter:

`http.request.method == "GET"`

Observed GET requests: **8**

GET requests are commonly used to retrieve webpages and other resources.

### POST Requests

Display filter:

`http.request.method == "POST"`

Observed POST requests: **0**

No POST requests were identified in this capture.

## 4. HTTP Response Analysis

Display filter:

`http.response`

Observed HTTP responses: **6**

### Successful Responses

Display filter:

`http.response.code == 200`

Observed packets: **3**

HTTP 200 indicates a successful response.

### Redirect Responses

Display filter:

`http.response.code == 301 || http.response.code == 302`

Observed packets: **1**

HTTP redirects are used to direct browsers to another URL.

### HTTP Error Responses

Display filter:

`http.response.code >= 400`

Observed packets: **0**

No HTTP client or server error responses were identified.

## 5. Client and Server IP Analysis

| Field | Value |
|---|---|
| Client IP | 10.71.47.162 |
| Server IP | 34.223.124.45 |
| Protocol | HTTP |
| Website | neverssl.com |

The client IP is a private IPv4 address, while the destination IP is a public IPv4 address.

## 6. HTTP Host Header Analysis

Observed Host header:

`neverssl.com`

The Host header identifies the website requested by the browser.

## 7. Overall Findings

| Investigation | Result |
|---|---:|
| Total HTTP packets | 17 |
| HTTP requests | 9 |
| GET requests | 8 |
| POST requests | 0 |
| HTTP responses | 6 |
| Status 200 | 3 |
| Redirects (301/302) | 1 |
| HTTP errors (4xx/5xx) | 0 |

## 8. SOC Analyst Analysis

During this investigation:

1. Identified HTTP traffic using Wireshark.
2. Analyzed GET and POST requests.
3. Examined HTTP response status codes.
4. Identified client and server IP addresses.
5. Examined the HTTP Host header.
6. Found no HTTP error responses in the examined capture.

No obvious malicious activity was established from these observations.

## Conclusion

Successfully completed a basic HTTP traffic investigation using Wireshark.

Skills practiced:
- HTTP packet analysis
- HTTP request and response identification
- GET and POST method analysis
- HTTP status code investigation
- Client-server IP identification
- Host header analysis

Security Note: HTTP traffic is unencrypted and may expose transmitted information. HTTPS should be used for sensitive communications.

Note: This investigation covers one network capture. These findings do not establish that all observed traffic is safe.
