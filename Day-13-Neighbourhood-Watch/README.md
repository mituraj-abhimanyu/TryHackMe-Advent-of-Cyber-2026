# Day 13 – Neighbourhood Watch

## TryHackMe | Advent of Cyber 2026

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![SOC](https://img.shields.io/badge/Focus-SOC%20Fundamentals-red)
![Blue Team](https://img.shields.io/badge/Track-Blue%20Team-blue)
![SIEM](https://img.shields.io/badge/Technology-SIEM-orange)
![Incident Response](https://img.shields.io/badge/Skill-Incident%20Response-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)

---

## 1. Lab Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 13 |
| Room Name | Neighbourhood Watch |
| Domain | Defensive Cybersecurity |
| Focus Area | SOC Fundamentals |
| Learning Track | Blue Team |
| Difficulty | Beginner |
| Lab Environment | Wareville Watch |
| Career Focus | SOC Analyst – Level 1 |
| Author | Mitu Raj |

**Room Link:** [TryHackMe – Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)

---

## 2. Executive Summary

This lab introduces the operational responsibilities of a Security Operations Centre (SOC) through a simulated security monitoring and investigation scenario.

The exercise focuses on interpreting security telemetry, validating alerts, examining network activity, correlating events, and determining appropriate escalation decisions.

It demonstrates the importance of evidence-based investigation and distinguishing suspicious activity from confirmed security incidents.

---

## 3. Learning Objectives

- Understand the purpose and responsibilities of a SOC.
- Understand SIEM architecture and log ingestion.
- Identify host-based and network-based log sources.
- Differentiate between events, logs, alerts, and incidents.
- Interpret network communication records.
- Understand alert triage and contextual analysis.
- Perform chronological security event analysis.
- Identify suspicious network behavior.
- Understand incident escalation procedures.
- Prepare professional analyst hand-off documentation.

---

## 4. Technical Concepts

### 4.1 Security Operations Centre (SOC)

A Security Operations Centre is a centralized security function responsible for monitoring, detecting, investigating, and responding to cybersecurity threats.

Core responsibilities include:

- Continuous security monitoring.
- Security alert investigation.
- Threat detection and analysis.
- Incident classification.
- Incident escalation.
- Security reporting.
- Coordination with incident response teams.

### 4.2 Security Information and Event Management (SIEM)

A SIEM platform centralizes security telemetry from multiple systems and enables analysts to identify potentially malicious activities.

Core capabilities include:

- Log collection and ingestion.
- Log parsing and normalization.
- Event correlation.
- Detection rule execution.
- Alert generation.
- Security investigation.
- Historical log analysis.
- Security reporting.

### 4.3 SIEM Operational Workflow

```text
Endpoints / Servers / Network Devices
                 |
                 v
          Log Collection
                 |
                 v
        Parsing & Normalization
                 |
                 v
         Event Correlation
                 |
                 v
          Detection Rules
                 |
                 v
          Alert Generation
                 |
                 v
        SOC Analyst Investigation
                 |
          +------+------+
          |             |
          v             v
      Case Closure   Escalation
```

### 4.4 Event vs Log vs Alert vs Incident

| Term | Description | Example |
|---|---|---|
| Event | An activity occurring within a system | User authentication |
| Log | Recorded information about system activity | Authentication record |
| Alert | Notification of potentially suspicious behavior | Unusual login detection |
| Incident | A validated security issue requiring response | Confirmed account compromise |

An alert requires investigation before it can be classified as a security incident.

---

## 5. Security Log Sources

### 5.1 Host-Based Log Sources

Host logs provide visibility into activities occurring within individual systems.

| Log Source | Security Visibility |
|---|---|
| Windows Event Logs | Authentication and system activities |
| Linux Authentication Logs | Login attempts and privilege usage |
| Endpoint Security Logs | Suspicious endpoint behavior |
| Server Logs | System and application operations |
| File Access Logs | File access and modification activities |

### 5.2 Network-Based Log Sources

Network telemetry provides visibility into communications between systems.

| Log Source | Security Visibility |
|---|---|
| Firewall Logs | Permitted and denied connections |
| DNS Logs | Domain resolution activities |
| Proxy Logs | Web access patterns |
| IDS/IPS Logs | Potential network threats |
| VPN Logs | Remote access activities |
| Network Flow Logs | Communication patterns between systems |

Combining endpoint and network telemetry improves investigative visibility and supports evidence correlation.

---

## 6. Network Log Analysis

Understanding network records is essential for identifying abnormal communication patterns.

| Field | Investigation Purpose |
|---|---|
| Timestamp | Establish the sequence of activity |
| Source | Identify the initiating system |
| Destination | Identify the receiving system |
| Action | Determine whether communication was permitted |
| Protocol | Identify the communication method |
| Destination Port | Identify the targeted service |
| Result | Understand the recorded outcome |

### Illustrative Network Record

The following example is synthetic and is not an extracted challenge answer.

```text
Timestamp:        10:30:15
Source:           WORKSTATION-01
Destination:      internal-server.local
Protocol:         TCP
Destination Port: 443
Action:           Allowed
```

A permitted connection does not necessarily indicate legitimate activity. Analysts must evaluate the destination, asset role, historical behavior, and relevant security policies.

---

## 7. Alert Triage and Investigation

Alert triage is the initial evaluation of a security notification to determine its relevance, severity, and required response.

### Investigation Methodology

1. Review the alert description.
2. Identify the affected asset.
3. Examine associated security records.
4. Establish the expected system behavior.
5. Review operational and maintenance context.
6. Correlate relevant events.
7. Assess the available evidence.
8. Determine the appropriate disposition.
9. Document the investigation.
10. Close or escalate the case.

### Alert Classification

| Classification | Description |
|---|---|
| Benign Activity | Legitimate activity that does not represent a threat |
| False Positive | A detection incorrectly identifies its intended threat condition |
| True Positive | The intended security detection condition is present |
| Suspicious Activity | Unusual behavior requiring additional investigation |
| Confirmed Incident | Validated security issue requiring response |

A correctly triggered detection may still represent authorized activity. A true-positive detection does not automatically establish a confirmed security incident.

---

## 8. Practical Lab Investigation

### 8.1 Investigation Scenario

The simulated environment presents a disruption affecting critical infrastructure within Wareville.

The analyst must review centralized security records, evaluate operational context, and determine which activity requires additional investigation.

### 8.2 Investigation Approach

- Establish a baseline of routine activity.
- Review the centralized monitoring environment.
- Examine security notifications.
- Compare system activity against authorized operations.
- Construct a chronological sequence of relevant events.
- Evaluate unexpected network communications.
- Investigate changes in asset availability.
- Separate observations from assumptions.
- Determine an appropriate escalation decision.

### 8.3 Evidence Evaluation

| Evidence Category | Analytical Purpose |
|---|---|
| Network Activity | Identify unexpected communications |
| Authentication Records | Establish account access context |
| Approved Destinations | Validate communication against policy |
| System Availability | Identify operational disruptions |
| Maintenance Records | Distinguish authorized activity from anomalies |
| Event Timeline | Establish temporal relationships |

Temporal correlation alone does not establish causation. Additional evidence is required before attributing an outage or security incident to a specific activity or individual.

---

## 9. Security Event Timeline Analysis

Timeline analysis enables SOC analysts to reconstruct the order of security-relevant activities.

### Illustrative Investigation Timeline

The following timeline uses synthetic data to demonstrate the analytical process.

| Time | Activity | Assessment |
|---|---|---|
| 10:00 | Scheduled system maintenance | Expected activity |
| 10:05 | Administrative authentication | Requires contextual validation |
| 10:08 | Unexpected outbound connection | Suspicious activity |
| 10:09 | Repeated outbound communication | Requires investigation |
| 10:12 | Monitoring service interruption | Potential operational impact |
| 10:15 | Security alert generated | Analyst review required |

The relationship between unexpected communication and service disruption should be investigated without prematurely concluding that one caused the other.

---

## 10. SOC Analyst Hand-off Report

The following is an illustrative Tier 1 analyst hand-off based on a generic monitoring scenario.

| Field | Details |
|---|---|
| Case ID | SOC-LAB-013 |
| Analyst | Mitu Raj |
| Investigation Type | Security Alert Triage |
| Affected Asset | Monitored Infrastructure Asset |
| Alert Category | Network Anomaly and Availability |
| Suggested Priority | Medium – Subject to Asset Criticality |
| Classification | Suspicious Activity |
| Disposition | Recommended for Further Investigation |
| Incident Confirmation | Not Established |

### Executive Finding

Unexpected network behavior associated with a monitored asset requires additional investigation following an interruption in monitoring visibility.

### Evidence Considerations

- Communication outside the expected operational baseline.
- Potential deviation from approved network policies.
- Changes in system availability.
- Authentication activity requiring contextual review.

### Recommended Next Actions

- Review detailed endpoint telemetry.
- Examine firewall and DNS records.
- Validate account authentication activity.
- Identify the destination and its operational purpose.
- Investigate potential unauthorized system changes.
- Assess the scope and business impact.
- Escalate to the appropriate investigation team.

### Investigation Limitations

The available evidence does not independently establish attacker identity, malicious intent, initial access method, or the root cause of the operational disruption.

---

## 11. Blue Team / SOC Analyst Perspective

This exercise demonstrates foundational responsibilities associated with a Level 1 SOC Analyst.

| SOC Responsibility | Practical Application |
|---|---|
| Security Monitoring | Reviewing centralized security telemetry |
| Alert Triage | Evaluating security notifications |
| Log Analysis | Interpreting host and network records |
| Event Correlation | Connecting related security activities |
| Threat Detection | Identifying abnormal behavior |
| Evidence Validation | Separating facts from assumptions |
| Incident Escalation | Transferring suspicious cases for deeper analysis |
| Documentation | Maintaining clear investigation records |
| Shift Hand-off | Communicating findings to the next analyst |

### Potential Detection Opportunities

- Unexpected outbound network connections.
- Communication with unauthorized destinations.
- Repeated abnormal connection attempts.
- Unexpected authentication activity.
- Loss of endpoint monitoring visibility.
- Unplanned service interruptions.
- Deviations from established operational baselines.

These behaviors are investigative indicators and should not independently be treated as proof of compromise.

---

## 12. Detection Engineering

### Conceptual Detection Rule

**Rule Name:** Unexpected Network Activity Followed by Monitoring Loss

**Objective:** Identify potentially suspicious communication preceding an interruption in asset monitoring.

**Required Data Sources:**

- Firewall logs.
- Network connection logs.
- Asset inventory.
- Approved destination records.
- System availability telemetry.

**Conceptual Logic:**

```text
IF an asset communicates with an
unapproved destination

AND repeated communication is observed

AND monitoring visibility is subsequently lost

THEN generate an alert for analyst investigation.
```

### Detection Considerations

- Asset criticality.
- Authorized maintenance windows.
- Approved destination lists.
- Network configuration changes.
- Legitimate application retries.
- Monitoring infrastructure failures.

This is a conceptual detection strategy and has not been validated against a production SIEM.

---

## 13. Tools and Technologies

### Lab Environment

| Tool / Technology | Purpose |
|---|---|
| TryHackMe | Cybersecurity learning platform |
| Wareville Watch | Simulated security monitoring environment |
| Web Browser | Lab interaction |
| Simulated SIEM | Centralized event and alert analysis |
| Security Logs | Investigation evidence |

### Industry-Relevant Technologies for Further Learning

| Technology | Application |
|---|---|
| Splunk | Security analytics and log correlation |
| Microsoft Sentinel | Cloud-native SIEM and security operations |
| Wazuh | Endpoint security monitoring |
| Elastic Security | Security analytics and threat detection |
| Wireshark | Network traffic investigation |
| Security Onion | Network security monitoring |

These industry tools are listed for further learning and are not claimed to have been used in this lab.

---

## 14. Screenshots & Practical Evidence

This section is reserved for sanitized screenshots captured during the authorized lab exercise.

### 14.1 Lab Overview

![Lab Overview](./Screenshots/01-lab-overview.png)

*Figure 1: Introduction to the SOC monitoring scenario.*

### 14.2 Wareville Watch Dashboard

![Wareville Watch Dashboard](./Screenshots/02-wareville-watch-dashboard.png)

*Figure 2: Simulated security monitoring interface.*

### 14.3 Network Log Analysis

![Network Log Analysis](./Screenshots/03-network-log-analysis.png)

*Figure 3: Examination of network communication records.*

### 14.4 SIEM Architecture and Log Collection

![SIEM Log Collection](./Screenshots/04-siem-log-collection.png)

*Figure 4: Centralized security telemetry and log collection workflow.*

### 14.5 Alert Triage

![Alert Triage](./Screenshots/05-alert-triage.png)

*Figure 5: Evaluation of security notifications using operational context.*

### 14.6 Security Event Timeline

![Security Event Timeline](./Screenshots/06-event-timeline.png)

*Figure 6: Chronological analysis of security-relevant activity.*

### 14.7 Incident Escalation

![Incident Escalation](./Screenshots/07-incident-escalation.png)

*Figure 7: Documentation of the alert disposition and escalation workflow.*

### 14.8 SOC Analyst Hand-off

![SOC Analyst Handoff](./Screenshots/08-analyst-handoff.png)

*Figure 8: Evidence-based communication of investigative findings.*

### 14.9 Room Completion

![Room Completion](./Screenshots/09-room-completion.png)

*Figure 9: Lab completion evidence with challenge answers and flags removed.*

---

## 15. Skills Developed

- Security Operations Fundamentals
- SIEM Fundamentals
- Security Log Analysis
- Network Log Interpretation
- Alert Triage
- Event Correlation
- Security Timeline Analysis
- Threat Detection Fundamentals
- Evidence-Based Investigation
- Incident Classification
- Incident Escalation
- Detection Engineering Fundamentals
- SOC Analyst Reporting
- Professional Security Documentation

---

## 16. Real-World Applications

The concepts covered in this exercise are relevant to:

- Enterprise security operations.
- Critical infrastructure monitoring.
- Managed Security Service Providers (MSSPs).
- Banking and financial security operations.
- Healthcare security monitoring.
- Cloud security operations.
- Incident response teams.
- Network security monitoring.
- Security detection engineering.

---

## 17. Key Takeaways

- Centralized monitoring improves security visibility.
- Security alerts require contextual investigation.
- Host and network logs provide complementary evidence.
- Understanding normal behavior is essential for identifying anomalies.
- Chronological analysis supports security investigations.
- Suspicious activity does not automatically confirm an incident.
- Analysts must avoid unsupported attribution.
- Clear escalation reports improve incident response efficiency.
- Accurate documentation is an essential SOC Analyst skill.

---

## 18. Personal Reflection

This exercise highlights the importance of analytical thinking, contextual awareness, and evidence-based decision-making within security operations.

The concepts provide a foundation for understanding how SOC analysts investigate security alerts, correlate telemetry, identify abnormal behavior, and communicate findings.

For my SOC Analyst learning journey, these fundamentals are particularly valuable because effective security monitoring requires both technical knowledge and structured investigative judgment.

My next learning objective is to apply these concepts within practical SIEM environments and develop hands-on experience with security queries, detection rules, and incident investigation.

---

## 19. References

- [TryHackMe – Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Elastic Security Documentation](https://www.elastic.co/docs/solutions/security)

---

## 20. Ethical Disclaimer

This documentation is intended exclusively for educational purposes and professional cybersecurity skill development.

All practical activities must remain within authorized lab environments. Illustrative investigation records and detection logic are provided for learning purposes and do not represent independently verified production incidents.

No challenge flags, credentials, sensitive information, or direct challenge answers are included.

---
<img width="1910" height="916" alt="image" src="https://github.com/user-attachments/assets/bf3fd910-fb8e-47b6-a551-ccc66b1516a6" />
<img width="1912" height="925" alt="image" src="https://github.com/user-attachments/assets/97b6d71c-1da4-4ad7-8f2e-386d82bc134b" />


**Author:** Mitu Raj

**Learning Journey:** TryHackMe Advent of Cyber 2026

**Day:** 13 – Neighbourhood Watch

**Career Path:** SOC Analyst | Blue Team | Defensive Cybersecurity

**Continuous Learning | Practical Investigation | Professional Development**
