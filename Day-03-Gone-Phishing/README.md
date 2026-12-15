# 🎣 Day 03 – Gone Phishing

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red?style=for-the-badge&logo=tryhackme)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-green?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Phishing%20Detection-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team-orange?style=for-the-badge)

## 📌 Room Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 03 |
| Room Name | Gone Phishing |
| Category | Phishing & Email Security |
| Security Domain | Blue Team / SOC |
| Learning Focus | Phishing Detection and Email Investigation |

**Official Room:** https://tryhackme.com/room/phishing-aoc2026-o2380uhfet

---

## 🎯 Learning Objectives

The objective of this room was to understand how phishing attacks exploit human behaviour and how security analysts can identify suspicious emails.

Key learning objectives:

- Understand phishing and social engineering.
- Identify common psychological manipulation techniques.
- Recognize suspicious sender addresses.
- Detect lookalike domains.
- Identify masked or misleading URLs.
- Understand common phishing indicators.
- Learn safe methods for inspecting suspicious links.
- Practice distinguishing legitimate emails from phishing attempts.

---

## 📚 1. Understanding Phishing

Phishing is a type of social engineering attack in which an attacker impersonates a trusted person or organization to manipulate victims into performing actions that may compromise their security.

Attackers commonly attempt to:

- Steal login credentials.
- Obtain sensitive personal information.
- Distribute malicious links or attachments.
- Gain unauthorized access to accounts.
- Manipulate users into transferring money.
- Compromise organizational systems.

Phishing attacks primarily exploit human trust and decision-making.

### Common Targets

- Employees
- Students
- Customers
- Financial departments
- IT administrators
- Organizational management

---

## 🧠 2. Why Phishing Works

Phishing attacks often use psychological manipulation to influence users.

### Common Persuasion Techniques

**1. Authority**

Attackers impersonate trusted individuals or organizations, such as managers, banks, IT departments, or government authorities.

**2. Urgency**

Attackers create pressure by claiming that immediate action is required.

Examples include:
- Account suspension warnings.
- Immediate password reset requests.
- Expiring offers.
- Urgent payment instructions.

**3. Tempting Offers**

Attackers use attractive offers to encourage users to click links or share information.

Examples include:
- Free gifts.
- Financial rewards.
- Special discounts.
- Unexpected job opportunities.

### Security Perspective

Understanding these psychological techniques helps security professionals recognize suspicious communication and educate users about social engineering threats.

---

## 🔍 3. Identifying Phishing Red Flags

One of the most important parts of phishing detection is examining the actual details of an email instead of trusting its appearance.

### Five Important Warning Signs

**1. Suspicious Sender Address**

The display name shown in an email can be misleading.

An attacker may use the name of a legitimate organization while sending the message from an unrelated email address.

Always inspect the complete sender address and domain.

**2. Lookalike Domains**

Attackers create domains that closely resemble legitimate websites.

For example, a domain may use:
- Misspelled organization names.
- Additional words.
- Missing characters.
- Similar-looking characters.

These techniques are designed to deceive users who do not carefully inspect URLs.

**3. Masked Links**

The visible text of a hyperlink may be different from its actual destination.

A button labelled "Verify Your Account" might redirect users to an unrelated or malicious website.

Always inspect the real destination before opening a link.

**4. Urgency and Pressure**

Phishing emails frequently attempt to prevent users from thinking carefully.

Messages may threaten account suspension, financial loss, or missed opportunities unless immediate action is taken.

**5. Generic Greetings**

Messages using greetings such as "Dear Customer" or "Dear User" may indicate mass-distributed communication.

However, a personalized greeting does not guarantee that an email is legitimate.

---

## 🌐 4. Safe URL Inspection

Before opening a suspicious link, inspect its actual destination.

### Desktop

Hover the mouse pointer over a hyperlink to preview its destination without clicking it.

### Mobile

Press and hold a hyperlink to preview the destination.

### Important Checks

- Does the domain match the expected organization?
- Are there spelling differences?
- Does the link redirect to an unrelated website?
- Is the URL shortened or masked?
- Was the message expected?

Never enter credentials into an unverified website.

For sensitive or unexpected requests, confirm the request using a separate, trusted communication channel.

---

## 📧 5. Practical Email Investigation

The practical exercise involved examining emails in a simulated organizational inbox and deciding whether each message was legitimate or a phishing attempt.

### Investigation Methodology

**Step 1 – Inspect the Sender**

Expand the sender information and examine the actual email address.

**Step 2 – Verify the Domain**

Compare the sender's domain with the organization's expected domain.

**Step 3 – Inspect Hyperlinks**

Preview the actual destination of links without opening suspicious URLs.

**Step 4 – Analyze the Message**

Look for:
- Unusual requests.
- Unexpected attachments.
- Urgent language.
- Suspicious offers.
- Generic greetings.
- Requests for confidential information.

**Step 5 – Evaluate the Context**

Determine whether the message is expected and whether the requested action makes sense.

**Step 6 – Make an Assessment**

Classify the email as legitimate or potentially malicious based on the available evidence.

**Step 7 – Report Suspicious Emails**

Avoid interacting with suspicious links or attachments. Report the message through the organization's approved security reporting process.

---

## 🛡️ 6. Blue Team / SOC Analyst Perspective

Phishing detection is an important responsibility within security operations.

A SOC Analyst must investigate suspicious emails, identify indicators of compromise, and determine whether an email could lead to account compromise or malware infection.

### Important Investigation Areas

- Sender email address.
- Sender domain reputation.
- Email subject and content.
- Reply-To address.
- Hyperlink destinations.
- Email headers.
- Authentication results such as SPF, DKIM, and DMARC.
- Suspicious attachments.
- Unexpected authentication activity.

### Important Email Security Concepts

**SPF (Sender Policy Framework)**

SPF helps domain owners specify which mail servers are authorized to send email on behalf of their domains.

**DKIM (DomainKeys Identified Mail)**

DKIM uses cryptographic signatures to help verify that an email was authorized by the signing domain and that signed content has not been modified.

**DMARC (Domain-based Message Authentication, Reporting and Conformance)**

DMARC builds on SPF and DKIM to provide domain-level email authentication policies and reporting.

These technologies help reduce email spoofing, but passing authentication checks does not automatically mean an email is safe.

---

## 🚨 7. Common Indicators of Phishing

| Indicator | Potential Security Concern |
|---|---|
| Unexpected sender | Sender impersonation |
| Lookalike domain | Domain spoofing or impersonation |
| Suspicious hyperlink | Credential theft |
| Unexpected attachment | Malware delivery |
| Urgent payment request | Business Email Compromise |
| Password verification request | Credential harvesting |
| Unusual login notification | Potential account compromise |

---

## 🔐 8. Defensive Security Recommendations

1. Provide regular phishing awareness training.
2. Enable Multi-Factor Authentication (MFA).
3. Implement SPF, DKIM, and DMARC.
4. Use secure email gateways.
5. Monitor suspicious authentication activity.
6. Block confirmed malicious domains and URLs.
7. Establish an email reporting procedure.
8. Investigate suspicious attachments safely.
9. Follow incident response procedures when an account is compromised.
10. Encourage independent verification of unexpected requests.

---

## 🛠️ 9. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| TryHackMe | Practical cybersecurity training |
| Email Headers | Investigating email origin and routing |
| SPF | Sender authorization |
| DKIM | Email cryptographic authentication |
| DMARC | Email authentication policy and reporting |
| Email Security Gateway | Filtering suspicious emails |
| URL Inspection | Examining suspicious destinations |

---

## 💡 10. Key Learnings

Through this exercise, I strengthened my understanding of:

- Phishing and social engineering.
- Psychological manipulation techniques.
- Suspicious sender identification.
- Lookalike domain detection.
- Masked hyperlink inspection.
- Safe URL verification.
- Email investigation methodology.
- Legitimate versus suspicious email assessment.
- Defensive email security practices.
- The role of phishing detection in SOC operations.

---

## 📸 11. Practical Evidence

Screenshots from my Day 3 learning session will be added here.

<img width="1896" height="907" alt="image" src="https://github.com/user-attachments/assets/0e4ecbaf-b2b3-40ee-96da-96ba5806ab91" />

<img width="1895" height="903" alt="image" src="https://github.com/user-attachments/assets/7597d118-c52d-4974-98e8-22ca9cf2d5b9" />

---

## 📈 12. Skills Developed

- Phishing Detection
- Social Engineering Awareness
- Email Security Analysis
- Suspicious URL Identification
- Domain Inspection
- Security Awareness
- Basic Threat Investigation
- Blue Team Fundamentals
- SOC Analyst Investigation Skills

---

## 📝 13. Personal Reflection

Day 3 of Advent of Cyber 2026 provided practical exposure to phishing detection and email security investigation.

One of the most important lessons was that an email should never be trusted simply because it looks professional or appears to come from a familiar organization.

Inspecting the actual sender address, checking link destinations, recognizing lookalike domains, and verifying unexpected requests through a trusted second channel are essential security practices.

From a Blue Team and SOC Analyst perspective, this exercise reinforced the importance of identifying social engineering attempts before they lead to credential theft or unauthorized access.

**Learning continues with Day 04!**

---

**Documentation:** Personal Learning Notes  
**Event:** TryHackMe Advent of Cyber 2026

*This documentation contains original educational notes and defensive security concepts. It does not publish challenge flags, credentials, or proprietary room answers.*
