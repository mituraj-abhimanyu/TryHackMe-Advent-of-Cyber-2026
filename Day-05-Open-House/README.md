# 🎄 Day 05 – Open House

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red)
![Day](https://img.shields.io/badge/Day-05-blue)
![Category](https://img.shields.io/badge/Category-OSINT-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 05
- **Room Name:** Open House
- **Category:** Open Source Intelligence (OSINT)
- **Difficulty:** Easy (Beginner Level)
- **Learning Focus:** Cybersecurity, Threat Intelligence & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy

## 🎯 Learning Objectives

The objective of this room was to understand how publicly available information can be used to gather intelligence and how information exposure can contribute to targeted cyberattacks.

**Key learning objectives:**

- Understand the fundamentals of Open Source Intelligence (OSINT).
- Explore publicly accessible website information.
- Understand the security risks of unprotected website resources.
- Learn how to analyze document metadata.
- Understand username reuse and identity correlation.
- Recognize how information exposure contributes to targeted phishing attacks.

## 📚 Topics Covered

### 1. Understanding Open Source Intelligence (OSINT)

Open Source Intelligence (OSINT) is the process of collecting and analyzing publicly available information to generate meaningful intelligence.

**Common sources of OSINT include:**

- Public websites.
- Social media platforms.
- Search engines.
- Online forums.
- Public documents.
- Employee directories.
- Public records.

**Why is OSINT important?**

OSINT helps cybersecurity professionals understand potential threats, investigate suspicious activities, and identify information exposure risks without exploiting system vulnerabilities.

### 2. Website Reconnaissance

Website reconnaissance involves examining publicly accessible website information to understand an organization and its digital presence.

**Common information exposed through websites:**

- Employee names.
- Job titles and responsibilities.
- Business email addresses.
- Organizational information.
- Public documents.
- Website directories.

**Security Risks:**

Excessive information disclosure can help attackers develop convincing phishing messages and impersonate legitimate individuals.

**Blue Team Perspective:**

Security analysts should assess publicly available organizational information and identify unnecessary exposure that could create security risks.

### 3. Website Crawler Directives and Access Control

Websites can provide instructions to search engine crawlers about which resources should or should not be accessed for indexing.

**Important security concepts:**

- Crawler directives are not access control mechanisms.
- Unlinked website pages are not necessarily private.
- Sensitive resources require proper authentication and authorization.
- Hiding a resource does not guarantee its security.

**Why does this matter?**

Organizations should not rely on obscurity to protect sensitive information. Proper access controls must be implemented to prevent unauthorized access.

### 4. File Metadata Analysis

Metadata is additional information stored within or associated with a file that describes its properties, origin, or creation details.

**Common metadata fields:**

| Metadata Field | Description |
|---|---|
| Author | Information about the document author. |
| Creator | Application used to create the document. |
| Producer | Software responsible for producing the file. |
| Creation Date | Date and time when the file was created. |
| Modification Date | Date and time when the file was modified. |
| GPS Location | Geographic information stored in supported media files. |

**ExifTool:**

ExifTool is a command-line utility used to read, analyze, and modify file metadata.

**Basic command:**

```bash
exiftool document.pdf
```

This command displays available metadata associated with a PDF document.

The filename is a generic example for educational purposes.

**Security Importance:**

Document metadata may unintentionally expose internal usernames, software information, timestamps, and other potentially sensitive details.

Organizations should review and sanitize metadata before publishing files publicly.

### 5. Username Reuse and Identity Correlation

Username reuse occurs when an individual uses the same username across multiple websites, applications, or online platforms.

This practice can create privacy and security risks by allowing information from different sources to be associated with a potentially common identity.

**Potential security risks:**

- Cross-platform identity correlation.
- Exposure of personal and professional information.
- Privacy violations.
- Targeted phishing.
- Social engineering attacks.

**OSINT tools introduced:**

| Tool | Purpose |
|---|---|
| Sherlock | Searches for usernames across supported online platforms. |
| WhatsMyName | Supports username-based account discovery. |
| ExifTool | Extracts and analyzes file metadata. |

Matching usernames alone does not confirm that multiple accounts belong to the same person. Additional evidence is necessary to validate findings.

### 6. Spear Phishing and Social Engineering

Spear phishing is a targeted phishing attack that uses personalized information to make fraudulent communications appear trustworthy.

Unlike generic phishing, spear phishing focuses on specific individuals or organizations.

| Attack Type | Description |
|---|---|
| Phishing | Fraudulent communication designed to deceive recipients. |
| Spear Phishing | Personalized phishing targeting specific individuals or organizations. |
| Social Engineering | Manipulation of individuals to disclose information or perform unsafe actions. |

**Why is OSINT relevant to phishing?**

Publicly available information can help attackers personalize fraudulent messages and make them appear more legitimate.

Understanding this relationship helps security professionals improve phishing awareness and reduce information exposure.

## 🛡️ Blue Team / SOC Analyst Perspective

OSINT is an important capability in defensive cybersecurity, threat intelligence, and security investigations.

A SOC Analyst should understand how publicly available information can contribute to security threats and support incident investigations.

**Important Monitoring and Investigation Activities:**

- Identify unnecessary public information exposure.
- Investigate suspicious emails and phishing attempts.
- Analyze potentially sensitive document metadata.
- Review publicly exposed organizational information.
- Correlate information from multiple reliable sources.
- Investigate potential impersonation attempts.
- Support threat intelligence investigations.
- Identify possible social engineering risks.

**Security Recommendations:**

- Remove unnecessary metadata before publishing documents.
- Implement proper authentication and access controls.
- Limit unnecessary disclosure of employee information.
- Conduct regular information exposure assessments.
- Educate employees about phishing and social engineering.
- Avoid unnecessary reuse of personal and professional identifiers.
- Verify intelligence using multiple reliable sources.
- Establish secure document publishing practices.

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- Open Source Intelligence fundamentals.
- Website reconnaissance.
- Public information gathering.
- Website crawler directives and access control limitations.
- File metadata analysis.
- ExifTool and its applications.
- Username reuse and identity correlation.
- Spear phishing and social engineering.
- Information exposure risks.
- OSINT from a Blue Team and SOC Analyst perspective.

## 🛠️ Tools & Technologies

- TryHackMe
- TryHackMe AttackBox
- Mozilla Firefox
- Linux Terminal
- ExifTool
- PDF Metadata Analysis
- Open Source Intelligence (OSINT)

**Additional tools introduced theoretically:**

- Sherlock
- WhatsMyName

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1872" height="906" alt="image" src="https://github.com/user-attachments/assets/9a2a8ef9-0156-42c5-be71-b9482f867f6f" />


<img width="1895" height="910" alt="image" src="https://github.com/user-attachments/assets/045e3a4a-e24e-42fd-afbf-67edecda18c5" />


## 📈 Skills Developed

- Open Source Intelligence (OSINT)
- Website Reconnaissance
- Information Gathering
- File Metadata Analysis
- Linux Command-Line Fundamentals
- Information Correlation
- Threat Intelligence Fundamentals
- Phishing Awareness
- Information Exposure Assessment
- Blue Team Fundamentals

## 📝 Personal Reflection

Day 5 helped me understand the importance of Open Source Intelligence in cybersecurity and how publicly available information can contribute to security risks.

I learned that attackers do not always need to exploit technical vulnerabilities to gather useful information. Public websites, document metadata, and reused usernames can expose information that may contribute to targeted phishing and social engineering attacks.

I also explored how ExifTool can be used to analyze file metadata and understand the security implications of publishing documents without proper review.

From a Blue Team and SOC Analyst perspective, this session highlighted the importance of information exposure management, threat intelligence, phishing investigations, and responsible information correlation.

I will continue improving my practical cybersecurity knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 5 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written for educational and portfolio purposes. No challenge flags, credentials, discovered identities, or proprietary room answers are published.*
