# Website Security Headers Monitor

A cybersecurity automation project built with **n8n**, **HTTP Request**, **Google Sheets**, and **Telegram**.

This project checks whether a website is using important HTTP security headers, calculates a security risk score, saves a monitoring report in Google Sheets, and sends a Telegram alert when critical headers are missing.

---

![n8n Workflow Overview](secheader_01.png)
![n8n Workflow Overview](secheader_02.png)

## Project Overview

The goal of this project is to create an automated website security headers monitor.

The workflow runs on a schedule, checks a target website, reads its HTTP response headers, analyzes whether key security headers are present or missing, calculates a risk score, stores the result in Google Sheets, and sends a Telegram alert if the website is considered high risk.

This project is designed as a practical demo of **web security monitoring**, **security automation**, and **alerting** using n8n.

---

## Tech Stack

* **n8n Cloud** — workflow automation platform
* **Schedule Trigger** — runs the workflow automatically
* **Set Node** — defines the target website and metadata
* **HTTP Request Node** — fetches website response headers
* **Code Node** — analyzes security headers and calculates risk
* **Google Sheets** — stores monitoring reports
* **IF Node** — checks if the website is high risk
* **Telegram Bot API** — sends high-risk alerts

No paid external API is required for this project.

---

## What Are HTTP Security Headers?

HTTP security headers are response headers that help browsers protect users and websites from common web security risks.

They can help reduce risks such as:

* clickjacking
* MIME sniffing
* XSS and script injection
* unsafe browser feature access
* HTTPS downgrade risks
* referrer data leakage
* weak content loading policies

This workflow checks for the presence of the following headers:

```txt id="06s85p"
Strict-Transport-Security
Content-Security-Policy
X-Frame-Options
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
```

---

## Main Features

### Scheduled Website Monitoring

The workflow runs automatically using a Schedule Trigger.

For demo usage, it can run every few minutes.

For production-style monitoring, it can run:

```txt id="a8c9lc"
Every hour
Every day at 09:00
```

---

### Website Target Configuration

The workflow uses a Set node to define the target website.

Example:

```txt id="qwn6oq"
websiteUrl: https://example.com
```

This makes the workflow easy to reuse with different websites.

---

### HTTP Header Fetching

The workflow sends a GET request to the target website and retrieves:

```txt id="jednl8"
statusCode
headers
response data
```

The important part is the HTTP response headers.

---

### Security Header Analysis

The Code node normalizes header names and checks whether the main security headers are present.

Headers checked:

```txt id="30qurh"
Strict-Transport-Security
Content-Security-Policy
X-Frame-Options
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
```

Each missing header adds to the final risk score.

---

### Risk Score Calculation

The workflow calculates a security risk score from `0` to `100`.

Missing security headers increase the score based on their importance.

Example weights:

```txt id="8pf0p8"
Strict-Transport-Security → 25 points
Content-Security-Policy → 25 points
X-Frame-Options → 15 points
X-Content-Type-Options → 10 points
Referrer-Policy → 10 points
Permissions-Policy → 10 points
Server error or missing status code → additional risk
```

---

### Risk Level Classification

The workflow classifies the result as:

```txt id="d69k1s"
0 - 34    → Low
35 - 69   → Medium
70 - 100  → High
```

---

### Google Sheets Reporting

Every scan result is saved in Google Sheets.

This creates a simple monitoring history for the website.

Stored fields include:

```txt id="c1j2dr"
Report ID
Timestamp
Website URL
Status Code
Response Time
HSTS
CSP
X-Frame-Options
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
Missing Headers
Risk Score
Risk Level
Recommendation
Action Taken
Notes
```

---

### Telegram Alerting

If the website is classified as high risk, the workflow sends a Telegram alert.

Example alert:

```txt id="87gbd3"
🚨 Website Security Headers Alert

A website is missing important security headers.

Website: https://example.com
Status Code: 200

Risk Level: High
Risk Score: 85/100

Missing Headers:
Strict-Transport-Security
Content-Security-Policy
X-Frame-Options

Recommendation:
Add Strict-Transport-Security to enforce HTTPS. Add Content-Security-Policy to reduce XSS and injection risks.

Action Taken:
High-risk alert prepared
```

---

## Workflow Structure

The workflow contains 7 nodes:

```txt id="6er4zp"
01 Schedule - Security Headers Check
02 Set - Website Target
03 HTTP Request - Fetch Website Headers
04 Code - Analyze Security Headers
05 Google Sheets - Save Security Report
06 IF - Missing Critical Headers?
07 Telegram - Send Security Headers Alert
```

---

## Workflow Flow

```txt id="v1impp"
01 Schedule - Security Headers Check
↓
02 Set - Website Target
↓
03 HTTP Request - Fetch Website Headers
↓
04 Code - Analyze Security Headers
↓
05 Google Sheets - Save Security Report
↓
06 IF - Missing Critical Headers?
   ├── true
   │   ↓
   │   07 Telegram - Send Security Headers Alert
   └── false
       end
```

---

## Node Details

### 01 Schedule - Security Headers Check

This node starts the workflow automatically.

Demo configuration:

```txt id="zpjlct"
Trigger Interval: Minutes
Minutes Between Triggers: 5
```

Suggested production-style configuration:

```txt id="ty0gze"
Every day at 09:00
```

---

### 02 Set - Website Target

This node defines metadata and the target website.

Fields:

```txt id="9v7bw7"
reportId
timestamp
websiteUrl
```

Example values:

```txt id="8959ve"
reportId: {{ $execution.id }}
timestamp: {{ $now.format('yyyy-MM-dd HH:mm:ss') }}
websiteUrl: https://example.com
```

---

### 03 HTTP Request - Fetch Website Headers

This node sends a GET request to the website.

Configuration:

```txt id="9n3s1x"
Method: GET
URL: {{ $json.websiteUrl }}
Include Response Headers and Status: ON
Response Format: Text / Auto
```

The important output fields are:

```txt id="qityne"
statusCode
headers
```

---

### 04 Code - Analyze Security Headers

This node analyzes the website headers.

It checks whether the following headers are present:

```txt id="y2rgmh"
strict-transport-security
content-security-policy
x-frame-options
x-content-type-options
referrer-policy
permissions-policy
```

It then produces:

```txt id="3bwu33"
presentHeaders
missingHeaders
missingHeadersCount
riskScore
riskLevel
recommendation
actionTaken
notes
```

---

### 05 Google Sheets - Save Security Report

This node saves the result in Google Sheets.

Google Sheet name:

```txt id="yrpvh8"
Website Security Headers Monitor
```

Tab name:

```txt id="lqztqy"
Reports
```

Columns:

```txt id="agpgqi"
Report ID
Timestamp
Website URL
Status Code
Response Time
HSTS
CSP
X-Frame-Options
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
Missing Headers
Risk Score
Risk Level
Recommendation
Action Taken
Notes
```

Example mappings:

```txt id="xfcg59"
Report ID: {{ $json.reportId }}
Timestamp: {{ $json.timestamp }}
Website URL: {{ $json.websiteUrl }}
Status Code: {{ $json.statusCode }}
Response Time: {{ $json.responseTime }}
HSTS: {{ $json.hsts }}
CSP: {{ $json.csp }}
X-Frame-Options: {{ $json.xFrameOptions }}
X-Content-Type-Options: {{ $json.xContentTypeOptions }}
Referrer-Policy: {{ $json.referrerPolicy }}
Permissions-Policy: {{ $json.permissionsPolicy }}
Missing Headers: {{ $json.missingHeaders.join(', ') }}
Risk Score: {{ $json.riskScore }}
Risk Level: {{ $json.riskLevel }}
Recommendation: {{ $json.recommendation }}
Action Taken: {{ $json.actionTaken }}
Notes: {{ $json.notes }}
```

---

### 06 IF - Missing Critical Headers?

This node checks if the website is high risk.

Condition:

```txt id="k1kp2m"
{{ $('04 Code - Analyze Security Headers').item.json.riskLevel }} equals High
```

If true, the workflow sends a Telegram alert.

If false, the workflow ends after saving the report.

---

### 07 Telegram - Send Security Headers Alert

This node sends an alert when the website is missing important security headers.

Message example:

```txt id="fppj6k"
🚨 Website Security Headers Alert

A website is missing important security headers.

Website: {{ $('04 Code - Analyze Security Headers').item.json.websiteUrl }}
Status Code: {{ $('04 Code - Analyze Security Headers').item.json.statusCode }}

Risk Level: {{ $('04 Code - Analyze Security Headers').item.json.riskLevel }}
Risk Score: {{ $('04 Code - Analyze Security Headers').item.json.riskScore }}/100

Missing Headers:
{{ $('04 Code - Analyze Security Headers').item.json.missingHeaders.join('\n') }}

Recommendation:
{{ $('04 Code - Analyze Security Headers').item.json.recommendation }}

Action Taken:
{{ $('04 Code - Analyze Security Headers').item.json.actionTaken }}
```

---

## Google Sheets Structure

Google Sheet:

```txt id="r5y34u"
Website Security Headers Monitor
```

Tab:

```txt id="ldz9oy"
Reports
```

Columns:

```txt id="ktlut0"
Report ID
Timestamp
Website URL
Status Code
Response Time
HSTS
CSP
X-Frame-Options
X-Content-Type-Options
Referrer-Policy
Permissions-Policy
Missing Headers
Risk Score
Risk Level
Recommendation
Action Taken
Notes
```

Example row:

| Report ID | Timestamp           | Website URL         | Status Code | Response Time | HSTS    | CSP     | X-Frame-Options | X-Content-Type-Options | Referrer-Policy | Permissions-Policy | Missing Headers                                                     | Risk Score | Risk Level | Recommendation                | Action Taken             | Notes                    |
| --------- | ------------------- | ------------------- | ----------: | ------------- | ------- | ------- | --------------- | ---------------------- | --------------- | ------------------ | ------------------------------------------------------------------- | ---------: | ---------- | ----------------------------- | ------------------------ | ------------------------ |
| 42        | 2026-05-28 21:15:00 | https://example.com |         200 | N/A           | Missing | Missing | Missing         | Present                | Missing         | Missing            | Strict-Transport-Security, Content-Security-Policy, X-Frame-Options |         85 | High       | Add missing security headers. | High-risk alert prepared | Missing headers detected |

---

## Test Websites

### Basic Test

```txt id="ounshn"
https://example.com
```

Expected result:

```txt id="q1hzvr"
Several security headers may be missing
Risk Level may be Medium or High
Google Sheets report is saved
Telegram alert is sent if risk is High
```

---

### Stronger Security Header Test

```txt id="9fssqg"
https://github.com
```

or:

```txt id="k9iunp"
https://www.cloudflare.com
```

Expected result:

```txt id="jzsmdt"
More security headers may be present
Risk Level may be lower
Google Sheets report is saved
Telegram alert may not be sent
```

---

## Business and Security Value

This project demonstrates a simple website security monitoring workflow.

It helps identify missing browser security controls such as:

* missing HTTPS enforcement
* missing Content Security Policy
* missing clickjacking protection
* missing MIME sniffing protection
* missing referrer policy
* missing browser permissions restrictions

This type of monitoring can be useful for:

* small businesses
* freelancers managing client websites
* web agencies
* internal IT teams
* security awareness demos
* cybersecurity portfolio projects

---

## Possible Real-World Use Cases

This workflow can be adapted for:

* client website security checks
* agency website maintenance
* daily website security monitoring
* security header compliance checks
* basic web hardening reports
* automatic alerts when security headers are missing
* lightweight website security audits

---

## Future Improvements

Possible upgrades:

* Monitor multiple websites from Google Sheets
* Add SSL certificate expiry check
* Add HTTP to HTTPS redirect check
* Add domain expiry monitoring
* Add DNS monitoring
* Add uptime status monitoring
* Add response time tracking
* Add weekly summary reports
* Add security header scoring dashboard
* Add Slack or Microsoft Teams alerts
* Add Notion/Jira/Trello ticket creation
* Add automatic remediation recommendations per header
* Add historical trend tracking
* Add support for custom allowed headers
* Add error handling for unreachable websites
* Add retry logic for temporary failures

---

## Security Notes

Before using this in production:

* Review what websites are being monitored.
* Avoid exposing private internal URLs in public screenshots.
* Do not publish Telegram bot tokens or credentials.
* Use a dedicated Telegram bot for alerting.
* Protect Google Sheets access permissions.
* Add error handling for offline websites.
* Add support for multiple target websites.
* Validate output before using it for compliance decisions.
* Treat this as a monitoring aid, not a complete security audit.

---

## Project Status

Current version: working demo

Implemented:

* Scheduled website check
* Target website configuration
* HTTP response header retrieval
* Security header analysis
* Risk score calculation
* Google Sheets report logging
* High-risk IF condition
* Telegram alert for missing critical headers

---

## Author

Built by **Iosif Castrucci**

GitHub: `iosif-castrucci-hub`
Email: `contact.iosifcastrucci@gmail.com`

---

## Disclaimer

This project is a demo cybersecurity automation workflow created for portfolio and educational purposes.

It is not a complete website security audit platform and should not be used as the only method for assessing website security.

For production use, add multi-site support, SSL checks, uptime monitoring, error handling, authentication, secure credential management, and a broader security review.

---

## License

This repository is intended for portfolio and educational purposes.
You may adapt the workflow structure for your own projects.
