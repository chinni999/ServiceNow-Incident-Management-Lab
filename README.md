# ServiceNow-Incident-Management-Lab
Hands-on ITSM project demonstrating incident management and network troubleshooting using ServiceNow.
# ServiceNow Incident Management Lab

## Project Overview

This project is a hands-on IT Service Management (ITSM) learning project developed using a ServiceNow Personal Developer Instance.

The objective was to understand how an IT support team manages incidents, performs initial troubleshooting, documents technical findings, assigns support groups, and completes the incident lifecycle.

## Project Objectives

- Understand IT Service Management fundamentals.
- Create and manage incident records using ServiceNow.
- Categorise incidents based on the reported technical issue.
- Assign incidents to appropriate support groups.
- Perform basic network troubleshooting using Windows command-line tools.
- Document investigation findings using Work Notes.
- Record resolution details and complete incident closure.
- Understand incident priorities, assignment and escalation workflows.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| ServiceNow | Incident Management and ITSM |
| Windows | Operating system troubleshooting |
| Command Prompt | Network diagnostics |
| ipconfig | IP configuration inspection |
| ping | Network connectivity testing |
| nslookup | DNS resolution testing |
| curl | HTTP/HTTPS connectivity testing |
| GitHub | Project documentation and version control |

## Practical Implementation

### 1. Incident Creation

Created a practice incident in ServiceNow:

**Incident:** INC0010002

**Short Description:** Employee unable to connect to office Wi-Fi.

Configured the incident category as Network and assigned it to the Help Desk assignment group.

### 2. Network Troubleshooting

Performed the following diagnostic tests on a Windows lab workstation:

| Command | Purpose | Result |
|---|---|---|
| `ipconfig /all` | Inspect IP configuration | IP configuration available |
| `ping 192.168.0.1` | Test default gateway | Successful |
| `ping 8.8.8.8` | Test external connectivity | Successful |
| `nslookup google.com` | Test DNS resolution | Successful |
| `curl.exe -I https://www.google.com` | Test HTTPS connectivity | HTTP 200 OK |

### 3. Incident Documentation

Recorded technical investigation findings using the ServiceNow Work Notes field.

Updated the incident assignment group to Help Desk and documented the investigation and diagnostic results.

### 4. Resolution and Closure

The reported Wi-Fi problem could not be reproduced on the available lab workstation.

The incident was documented using the resolution code **Not Resolved, Not Reproducible** and closed as a simulated training incident.

No technical repair was claimed because the affected employee's device was not available for testing.

## Key Learning Outcomes

- Understanding the ServiceNow incident lifecycle.
- Incident creation, categorisation and assignment.
- Basic network troubleshooting.
- IP addressing, DNS and gateway concepts.
- Technical documentation and Work Notes.
- Resolution codes and incident closure.
- Practical understanding of IT Service Desk workflows.

## Project Scope

This project was completed in a personal ServiceNow Developer Instance for learning and demonstration purposes. It is a simulated IT support exercise, not a production company help desk.

## Author

Pravalika P

B.Tech – Electrical and Electronics Engineering

Aspiring Associate Engineer | IT Support | Cloud Technology
