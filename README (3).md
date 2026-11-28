# Website Log Monitoring & Alerting with AWS CloudWatch

A hands-on DevOps / cloud monitoring project. A website is hosted on an **EC2 instance running nginx**. Its access logs are streamed to **Amazon CloudWatch Logs**, analysed with **Logs Insights**, visualised on a **CloudWatch Dashboard**, and monitored by **CloudWatch Alarms** that send an **email to my personal inbox via Amazon SNS** whenever bad requests (4xx / 5xx errors) occur.

> **Goal:** Create, analyse and monitor logs using CloudWatch, and get an email alert automatically when an error threshold is crossed.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture & Flow](#architecture--flow)
3. [AWS Services Used](#aws-services-used)
4. [Step-by-Step Implementation](#step-by-step-implementation)
5. [Understanding the Log Format](#understanding-the-log-format)
6. [HTTP Errors Explained](#http-errors-explained)
7. [Testing: Generating Bad Requests](#testing-generating-bad-requests)
8. [Log Analysis with Logs Insights](#log-analysis-with-logs-insights)
9. [Dashboard](#dashboard)
10. [Alarms & Email Notification](#alarms--email-notification)
11. [Results](#results)
12. [Troubleshooting](#troubleshooting)
13. [Future Improvements](#future-improvements)
14. [Repository Structure](#repository-structure)

---

## Project Overview

| Item | Detail |
|---|---|
| Cloud provider | AWS (Region: `us-east-1`, N. Virginia) |
| Web server | nginx on Amazon EC2 |
| Log group | `nginx-access` |
| Dashboard | `Nginx-Logs-Monitoringgg` |
| Alarms | `Nginx-4xx-High`, `High-500-Errors` |
| Notification | Amazon SNS email to personal mailbox |
| Test tool | `curl` |

**What this project demonstrates**
- Hosting a website and exposing it through nginx
- Shipping server logs to CloudWatch Logs in near real time
- Writing Logs Insights queries to analyse HTTP status codes
- Building a dashboard to visualise successful vs. failed requests
- Creating threshold-based alarms and wiring them to email alerts
- Validating the whole pipeline by deliberately triggering errors

---

## Architecture & Flow

```mermaid
flowchart LR
    A[User / curl] -->|HTTP request| B[EC2 + nginx<br/>Website]
    B -->|writes| C[/var/log/nginx/access.log/]
    C -->|CloudWatch Agent| D[CloudWatch Logs<br/>log group: nginx-access]
    D --> E[Logs Insights<br/>query & analysis]
    D --> F[Metric Filter<br/>counts 4xx / 5xx]
    E --> G[CloudWatch Dashboard]
    F --> H[CloudWatch Alarm]
    H -->|state = ALARM| I[SNS Topic]
    I --> J[Personal Email]
```

**Flow in words**
1. The website is uploaded to an EC2 instance and served by nginx.
2. Every request is written to the nginx access log.
3. The CloudWatch Agent sends the log lines to the `nginx-access` log group (one log stream per instance).
4. A **metric filter** turns matching log lines (4xx / 500 errors) into a numeric CloudWatch metric.
5. An **alarm** watches that metric. When the count crosses the threshold, the alarm goes to **In alarm**.
6. The alarm triggers an **SNS topic**, which emails me.
7. In parallel, a **dashboard** with a Logs Insights widget shows the breakdown of status codes.

---

## AWS Services Used

| Service | Purpose |
|---|---|
| **EC2** | Hosts the website with nginx |
| **IAM Role** | Lets EC2 / CloudWatch Agent write to CloudWatch Logs |
| **CloudWatch Logs** | Stores and indexes the nginx access logs |
| **CloudWatch Logs Insights** | Query language for log analysis |
| **CloudWatch Metric Filters** | Convert log patterns into metrics |
| **CloudWatch Alarms** | Detect threshold breaches |
| **CloudWatch Dashboards** | Visualise log data |
| **Amazon SNS** | Sends the email notification |

---

## Step-by-Step Implementation

### Step 1: Launch EC2 and host the website
1. Launch an EC2 instance (Amazon Linux / Ubuntu) with a security group allowing **HTTP (80)** and **SSH (22)**.
2. Install nginx and upload the website files:

```bash
sudo apt update && sudo apt install nginx -y        # Ubuntu
# sudo dnf install nginx -y                         # Amazon Linux
sudo systemctl enable --now nginx

# copy website files into the web root
sudo cp -r ./website/* /usr/share/nginx/html/
```

3. Open the instance public IP in a browser to confirm the site loads.

### Step 2: Give the instance permission to send logs
Attach an IAM role to the instance with the managed policy **`CloudWatchAgentServerPolicy`**.

### Step 3: Install and configure the CloudWatch Agent
```bash
sudo yum install amazon-cloudwatch-agent -y         # or download the .deb on Ubuntu
```

Agent configuration (`/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`):

```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/nginx/access.log",
            "log_group_name": "nginx-access",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 1
          }
        ]
      }
    }
  }
}
```

Start the agent:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json
```

Result: the log group `nginx-access` appears in CloudWatch with a log stream named after the instance ID.

> Note: the nginx log file must be readable by the agent. If no logs appear, check file permissions on `/var/log/nginx/`.

### Step 4: Create an SNS topic and subscribe my email
1. SNS > **Topics** > Create topic (Standard), e.g. `nginx-alerts`.
2. Create subscription: Protocol **Email**, Endpoint = my personal email.
3. Open the confirmation email from AWS and click **Confirm subscription**. (Alerts will not arrive until this is confirmed.)

### Step 5: Create metric filters
CloudWatch > Log groups > `nginx-access` > **Metric filters** > Create.

| Filter | Pattern (example) | Metric |
|---|---|---|
| 4xx errors | `%" 4[0-9]{2} %` | `Http4xxCount` |
| 500 errors | `%" 500 %` | `Http500Count` |

- Metric namespace: `NginxLogs`
- Metric value: `1`, Default value: `0`

> Adjust the pattern to match what you configured. The idea is to match the status code that follows the quoted request in each log line.

### Step 6: Create the alarms
| Alarm | Metric | Statistic | Period | Threshold | Action |
|---|---|---|---|---|---|
| `Nginx-4xx-High` | `Http4xxCount` | Sum | 1 minute | `<threshold>` (e.g. >= 5) | Notify SNS `nginx-alerts` |
| `High-500-Errors` | `Http500Count` | Sum | 1 minute | `<threshold>` (e.g. >= 1) | Notify SNS `nginx-alerts` |

- Alarm action: **In alarm** -> SNS topic -> email.
- Missing data treatment is set so that "no data" does not falsely fire the alarm.

### Step 7: Build the dashboard
1. CloudWatch > Dashboards > Create dashboard `Nginx-Logs-Monitoringgg`.
2. Add widget > **Logs table / Logs Insights** > log group `nginx-access`.
3. Use the query from [Log Analysis](#log-analysis-with-logs-insights), choose a **Pie / donut** visualisation, and save.

### Step 8: Test everything
Generate good and bad requests (see [Testing](#testing-generating-bad-requests)), then confirm the logs, dashboard, alarm state and email.

---

## Understanding the Log Format

nginx writes each request as one line:

```
::1 - - [30/Oct/2026:17:58:03 +0000] "GET /nonexistent-1 HTTP/1.1" 404 162 "-" "curl/8.18.0"
```

| Part | Meaning |
|---|---|
| `::1` | Client IP (here: localhost, IPv6) |
| `[30/Oct/2026:17:58:03 +0000]` | Timestamp (UTC) |
| `"GET /nonexistent-1 HTTP/1.1"` | HTTP method, path requested, protocol |
| `404` | **HTTP status code** (the value we monitor) |
| `162` | Response size in bytes |
| `"curl/8.18.0"` | User agent (the client tool) |

---

## HTTP Errors Explained

Status codes are grouped by their first digit:

| Range | Category | Who is at fault |
|---|---|---|
| 2xx | Success | n/a |
| 3xx | Redirection | n/a |
| **4xx** | **Client errors** | The request is wrong |
| **5xx** | **Server errors** | The server failed |

### 4xx: Client errors (a "bad request")

| Code | Name | Meaning / common cause |
|---|---|---|
| 400 | Bad Request | Malformed request, invalid syntax or headers |
| 401 | Unauthorized | Authentication missing or invalid |
| 403 | Forbidden | Authenticated but not allowed; permission or IP block |
| **404** | **Not Found** | The URL/page does not exist. **This is the error I generated in testing.** |
| 405 | Method Not Allowed | Wrong HTTP method (e.g. POST to a GET-only page) |
| 408 | Request Timeout | Client took too long to send the request |
| 413 | Payload Too Large | Upload exceeds `client_max_body_size` |
| 414 | URI Too Long | URL exceeds server limit |
| 429 | Too Many Requests | Rate limit hit; often bots or abuse |
| 499 | Client Closed Request | nginx-specific: client disconnected before the reply |

### 5xx: Server errors

| Code | Name | Meaning / common cause |
|---|---|---|
| **500** | **Internal Server Error** | Generic server/application failure; monitored by `High-500-Errors` |
| 502 | Bad Gateway | nginx got an invalid response from the upstream app |
| 503 | Service Unavailable | Server overloaded, down or in maintenance |
| 504 | Gateway Timeout | Upstream app took too long to respond |

**Why monitor them?**
- A spike in **404s** can mean broken links, a deployment problem, or scanners probing the site.
- Spikes in **401/403/429** can indicate brute force attempts or abuse.
- **5xx** errors mean real users are affected and the service itself needs attention.

---

## Testing: Generating Bad Requests

I validated the pipeline by calling the server with `curl` from the instance:

```bash
# Successful requests (200)
for i in {1..5}; do curl -s -o /dev/null http://localhost/; done

# Bad requests (404): pages that do not exist
for i in {1..10}; do curl -s -o /dev/null http://localhost/nonexistent-$i; done
```

**Observed in CloudWatch:**
- Log events appeared in stream `i-xxxxxxxxxxxxxxxxx` showing `200` for `/` and `404` for `/nonexistent-N`.
- Within about a minute the alarm `Nginx-4xx-High` changed to **In alarm**.
- An email was delivered to my personal inbox.
- `High-500-Errors` stayed at **Insufficient data** because no 500 errors were generated (expected).

---

## Log Analysis with Logs Insights

**Count requests by HTTP status code** (used for the dashboard):

```sql
parse @message /" (?<status>\d{3}) /
| stats count(*) as total by status
```

How it works:
- `parse` extracts the 3-digit status code into a field called `status`.
- `stats count(*) ... by status` counts how many requests returned each code.

**More useful queries**

```sql
-- Only 4xx errors, newest first
parse @message /" (?<status>\d{3}) /
| filter status like /^4/
| sort @timestamp desc
| limit 50

-- Error trend over time (1-minute buckets)
parse @message /" (?<status>\d{3}) /
| stats count(*) as hits by bin(1m), status

-- Most requested missing pages
parse @message /"(?<method>\w+) (?<path>\S+) [^"]*" (?<status>\d{3})/
| filter status = "404"
| stats count(*) as hits by path
| sort hits desc
```

---

## Dashboard

**Name:** `Nginx-Logs-Monitoringgg`

| Widget | Type | Shows |
|---|---|---|
| Status code breakdown | Logs Insights, donut chart | Share of `200` vs `404` (and any other codes) |

Settings: time range 3h, auto-refresh 10 seconds.

Screenshots go in `/screenshots`:
- `log-events.png`
- `alarms.png`
- `dashboard.png`
- `email-alert.png`

---

## Alarms & Email Notification

```
Metric filter -> Metric -> Alarm (In alarm) -> SNS topic -> Email
```

| Alarm | Purpose | State seen during test |
|---|---|---|
| `Nginx-4xx-High` | Detect a burst of client errors (404 etc.) | **In alarm** |
| `High-500-Errors` | Detect server failures | **Insufficient data** (no 500s occurred) |

The email contains the alarm name, the state change (OK -> ALARM), the reason (threshold crossed) and the time.

---

## Results

- Logs from the website are collected centrally in CloudWatch in near real time.
- Bad requests are visible instantly in the dashboard and in log events.
- The alarm reacted within seconds to a minute of the test burst.
- Email alert delivery to a personal mailbox was confirmed.
- The full chain **website -> logs -> analysis -> dashboard -> alarm -> email** works end to end.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| No log group / no logs | Check IAM role, agent status (`systemctl status amazon-cloudwatch-agent`), file path in config |
| Alarm triggers but no email | Confirm the SNS subscription; check the spam folder |
| Alarm stuck on *Insufficient data* | Metric has no data points yet; set the metric filter default value to `0` or treat missing data as not breaching |
| Dashboard widget empty | Widen the time range; ensure the query scope is the correct log group |
| Metric filter not counting | Test the pattern against sample log events in the console |

---

## Future Improvements
- Add alarms for 502 / 503 / 504 and 429
- Add a time-series widget (`bin(1m)`) to see when spikes happen
- Use a composite alarm or anomaly detection
- Send alerts to Slack / Teams via SNS + Lambda
- Archive logs to **S3** for long-term retention (log group retention is currently 1 day)
- Define the whole setup as **Infrastructure as Code** (CloudFormation / Terraform)

---

## Repository Structure

```
.
├── README.md
├── website/                      # website files uploaded to EC2
├── config/
│   └── amazon-cloudwatch-agent.json
├── queries/
│   └── logs-insights-queries.txt
└── screenshots/
    ├── log-events.png
    ├── alarms.png
    ├── dashboard.png
    └── email-alert.png
```

---

## Author
**Sakshi Chavan**: Cloud / DevOps learner
GitHub: Bytehunter Sakshi
