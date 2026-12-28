# Day 12 – Last Cookie Standing

## TryHackMe | Advent of Cyber 2026

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Web Security](https://img.shields.io/badge/Focus-Web%20Security-red)
![Blue Team](https://img.shields.io/badge/Track-Blue%20Team-blue)
![Python](https://img.shields.io/badge/Language-Python-yellow)
![SOC](https://img.shields.io/badge/Career-SOC%20Analyst-green)

## 1. Lab Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 12 |
| Room Name | Last Cookie Standing |
| Domain | Web Application Security |
| Vulnerability | Race Condition |
| Vulnerability Classification | CWE-362 / CWE-367 |
| Learning Approach | Practical Security Investigation |
| Career Focus | SOC Analyst / Blue Team |
| Tools | Python, Web Browser, HTTP, TryHackMe AttackBox |

**Room Link:** [Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)

---

## 2. Executive Summary

This lab explores race condition vulnerabilities in web applications, focusing on concurrency-related weaknesses in backend business logic.

The scenario involves an incident management portal where overlapping requests can cause unauthorized duplication of investigation tokens.

The exercise demonstrates why application security depends not only on authentication and input validation but also on consistent state management and secure transaction processing.

---

## 3. Learning Objectives

- Understand concurrency-related security vulnerabilities.
- Analyze HTTP requests and API behavior.
- Identify weaknesses in application business logic.
- Understand Python-based concurrent request testing.
- Differentiate between normal and abnormal application behavior.
- Explore race condition detection from a SOC perspective.
- Understand secure backend design and mitigation techniques.

---

## 4. Technical Concepts

### 4.1 Race Condition

A race condition occurs when the outcome of an operation depends on the execution order or timing of multiple processes accessing shared resources.

Potential security consequences include:

- Duplicate transactions.
- Unauthorized resource allocation.
- Inconsistent application records.
- Business logic violations.
- Financial losses.
- Abuse of application functionality.

### 4.2 Time-of-Check to Time-of-Use (TOCTOU)

TOCTOU describes a weakness in which a resource's condition changes between its validation and subsequent use.

Without appropriate synchronization, an application may make decisions using outdated information.

### 4.3 HTTP and API Security

APIs provide communication between application components. Sensitive operations must enforce security policies regardless of request frequency, execution order, or client behavior.

Important concepts include:

- HTTP request methods.
- API endpoints.
- Request and response analysis.
- Server-side validation.
- Application state management.
- Concurrent request processing.

### 4.4 AI-Assisted Security Decisions

AI-generated recommendations should not replace deterministic backend security controls.

Applications must independently enforce authorization, transaction integrity, and resource allocation policies.

---

## 5. Practical Lab Methodology

The investigation follows a structured security testing approach:

1. Examine the application's intended functionality.
2. Establish a baseline using normal interactions.
3. Identify the security-sensitive operation.
4. Compare sequential and concurrent request behavior.
5. Review application records for inconsistencies.
6. Evaluate the underlying security weakness.
7. Identify appropriate defensive controls.

All testing is restricted to the authorized TryHackMe lab environment.

---

## 6. Vulnerability Analysis

| Security Attribute | Analysis |
|---|---|
| Vulnerability Type | Race Condition |
| Attack Surface | Web Application API |
| Root Cause | Insufficient synchronization of shared application state |
| Security Impact | Unauthorized duplication of resources |
| Affected Security Principle | Integrity |
| Vulnerability Category | Business Logic and Concurrency Weakness |
| Detection Sources | API logs, application logs, database audit records |

The primary security concern is the application's inability to maintain consistent business rules during simultaneous operations.

---

## 7. Real-World Security Implications

Race conditions can affect several industries and application types.

| Application | Potential Impact |
|---|---|
| Online Banking | Duplicate financial transactions |
| E-commerce | Repeated redemption of discount coupons |
| Digital Wallets | Incorrect account balances |
| Ticket Booking | Duplicate reservations |
| Inventory Systems | Inconsistent stock allocation |
| Authentication Systems | Unintended token issuance |
| Incident Management | Inconsistent investigation records |

The severity depends on the affected functionality, privileges, and potential business impact.

---

## 8. Blue Team / SOC Analyst Perspective

From a defensive security perspective, race conditions may produce unusual patterns in application telemetry.

### Potential Indicators of Suspicious Activity

- Multiple requests targeting the same sensitive operation within a short time window.
- Repeated requests associated with the same resource identifier.
- Unexpected duplicate successful transactions.
- Inconsistent application and database records.
- Unusual API request frequency.
- Resource creation exceeding established business limits.

These indicators require investigation because legitimate application retries and parallel processing can produce similar patterns.

### Relevant Log Sources

| Log Source | Investigation Purpose |
|---|---|
| Web Server Logs | Identify repeated HTTP requests |
| API Gateway Logs | Analyze request frequency and endpoint activity |
| Application Logs | Identify business logic violations |
| Database Audit Logs | Investigate duplicate records |
| WAF Logs | Review suspicious request patterns |
| SIEM Platform | Correlate security events across multiple sources |

### SOC Investigation Workflow

1. Identify anomalous API activity.
2. Review request timestamps and resource identifiers.
3. Correlate application, network, and database telemetry.
4. Determine whether repeated operations were authorized.
5. Assess the scope and business impact.
6. Preserve relevant evidence.
7. Escalate confirmed vulnerabilities to the application security team.
8. Validate remediation and monitor for recurrence.

---

## 9. Detection Engineering

A potential detection rule could identify multiple successful resource-creation events associated with the same resource identifier within a short period.

### Conceptual Detection Logic

- Group application events by resource identifier.
- Count successful resource-creation operations.
- Compare the count against the permitted business limit.
- Generate an alert when the limit is exceeded.
- Enrich the alert with timestamps, request identifiers, user information, and source IP addresses.

This is a conceptual detection strategy rather than a tested production SIEM rule.

---

## 10. Mitigation and Prevention

| Security Control | Purpose |
|---|---|
| Atomic Operations | Prevent partial or conflicting state changes |
| Database Locking | Coordinate access to shared resources |
| Database Transactions | Maintain data consistency |
| Unique Constraints | Prevent unauthorized duplicate records |
| Idempotency Controls | Prevent repeated operations from creating additional effects |
| Server-Side Validation | Enforce application security policies |
| Rate Limiting | Reduce excessive request activity |
| Security Monitoring | Detect abnormal application behavior |

Rate limiting is a supplementary defense and should not be treated as a complete solution to concurrency vulnerabilities.

---

## 11. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Security testing and automation |
| Python Requests | HTTP communication |
| Concurrent Futures | Concurrent task execution |
| Web Browser | Application interaction |
| HTTP / REST API | Client-server communication |
| TryHackMe AttackBox | Authorized security testing environment |

---

## 12. Skills Developed

- Web Application Security
- API Security Fundamentals
- Race Condition Analysis
- Business Logic Vulnerability Assessment
- Python Security Automation
- Concurrent Request Analysis
- Application Log Investigation
- Threat Detection Fundamentals
- Incident Investigation
- Vulnerability Remediation
- Security Documentation
- Blue Team Methodology

---

## 13. Key Takeaways

- Application security must account for concurrent operations.
- Authentication alone cannot prevent business logic vulnerabilities.
- Backend security policies must remain consistent under simultaneous requests.
- Application and database logs are valuable sources of investigative evidence.
- AI recommendations must be supported by independently enforced security controls.
- Effective security requires collaboration between SOC analysts, developers, and application security teams.

---

## 14. Personal Reflection

This lab provides valuable insight into how concurrency-related weaknesses can affect application integrity.

From a SOC Analyst perspective, understanding application-level vulnerabilities is important for recognizing suspicious API activity, investigating abnormal transactions, and correlating security events.

The exercise reinforces the importance of combining offensive security knowledge with defensive monitoring and secure application design.

---

## 15. References

- [TryHackMe – Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)
- [CWE-362 – Concurrent Execution Using Shared Resource with Improper Synchronization](https://cwe.mitre.org/data/definitions/362.html)
- [CWE-367 – Time-of-check Time-of-use Race Condition](https://cwe.mitre.org/data/definitions/367.html)
- [OWASP – API Security](https://owasp.org/API-Security/)
- [Python – Concurrent Futures Documentation](https://docs.python.org/3/library/concurrent.futures.html)

---

## Ethical Disclaimer

This documentation is intended exclusively for educational purposes and professional cybersecurity skill development.

Security testing must only be performed in authorized environments. No challenge flags, credentials, sensitive tokens, or proprietary challenge answers are included.

---
<img width="1896" height="910" alt="image" src="https://github.com/user-attachments/assets/6245b20a-dd40-43d6-9856-f6bbcbf1132c" />
<img width="1871" height="918" alt="image" src="https://github.com/user-attachments/assets/2c85928c-5f74-465b-9600-291b076b4a68" />

**Learning Journey:** TryHackMe Advent of Cyber 2026

**Day:** 12

**Career Path:** SOC Analyst | Blue Team | Cybersecurity

**Author:** Mitu Raj
