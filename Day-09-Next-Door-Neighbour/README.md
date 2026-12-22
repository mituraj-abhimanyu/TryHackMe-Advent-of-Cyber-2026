# 🎄 Day 09 – Next Door Neighbour

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red)
![Day](https://img.shields.io/badge/Day-09-blue)
![Category](https://img.shields.io/badge/Category-IDOR-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 09
- **Room Name:** Next Door Neighbour
- **Category:** Insecure Direct Object Reference (IDOR)
- **Difficulty:** Easy (Beginner Level)
- **Learning Focus:** Web Security, Access Control & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v

## 🎯 Learning Objectives

The objective of this room was to understand Insecure Direct Object Reference vulnerabilities and explore how improper authorization can expose sensitive user information.

**Key learning objectives:**

- Understand the fundamentals of IDOR vulnerabilities.
- Learn the difference between authentication and authorization.
- Understand URL parameters and object identifiers.
- Recognize improper access control mechanisms.
- Understand enumeration and predictable identifiers.
- Explore Base64 encoding and its security limitations.
- Understand why hiding object identifiers does not resolve access control vulnerabilities.
- Learn the importance of server-side authorization.

## 📚 Topics Covered

### 1. Insecure Direct Object Reference (IDOR)

Insecure Direct Object Reference is a web application vulnerability that occurs when an application exposes a reference to an internal resource without properly verifying whether the requesting user has permission to access it.

**Common resources affected by IDOR vulnerabilities:**

- User profiles.
- Account information.
- Personal documents.
- Customer records.
- Order details.
- Financial information.
- Private messages.
- Subscription information.

**Why is IDOR dangerous?**

IDOR vulnerabilities can allow unauthorized access to sensitive information, resulting in privacy violations, data breaches, and unauthorized modification of application resources.

IDOR is commonly associated with the Broken Access Control category of the OWASP Top 10.

### 2. Authentication vs. Authorization

Authentication and authorization are two fundamental components of application security.

| Concept | Description | Example |
|---|---|---|
| Authentication | Verifies the identity of a user. | Logging in with a username and password. |
| Authorization | Determines which resources or actions a user is permitted to access. | Allowing users to access only their own private records. |

**Authentication methods:**

- Username and password.
- Multi-Factor Authentication (MFA).
- Biometric authentication.
- Security tokens.
- Digital certificates.

**Authorization mechanisms:**

- Role-Based Access Control (RBAC).
- Attribute-Based Access Control (ABAC).
- Access Control Lists (ACLs).
- Resource ownership verification.
- Permission-based access control.

**Important Security Concept:**

Successful authentication does not automatically grant permission to access every resource within an application.

An application must independently verify whether each requested action is authorized.

### 3. URL Parameters and Object Identifiers

URL parameters allow clients to provide additional information to a web application.

**Generic URL example:**

```text
https://example.com/profile?record=100
```

**URL components:**

| Component | Purpose |
|---|---|
| `https://` | Communication protocol. |
| `example.com` | Website domain. |
| `/profile` | Resource path. |
| `?` | Beginning of the query string. |
| `record` | Parameter name. |
| `100` | Parameter value. |

An object identifier is a value used by an application to reference a particular resource.

**Common object identifiers:**

- Account identifiers.
- Customer identifiers.
- Document identifiers.
- Order identifiers.
- Product identifiers.
- Database record identifiers.

**Security Importance:**

Object identifiers received from clients should be treated as untrusted input.

Applications must verify that the requesting user has permission to access the referenced resource before returning information.

### 4. Broken Access Control

Broken Access Control occurs when an application fails to enforce appropriate restrictions on user actions or resource access.

**Common examples:**

- Unauthorized access to private user information.
- Access to restricted administrative functionality.
- Unauthorized modification of application resources.
- Access to confidential documents.
- Missing ownership verification.
- Improper permission enforcement.

**Types of access control violations:**

| Type | Description |
|---|---|
| Horizontal Privilege Escalation | Accessing resources belonging to another user with a similar privilege level. |
| Vertical Privilege Escalation | Gaining access to functionality intended for users with higher privileges. |

IDOR vulnerabilities can result in horizontal privilege escalation and, depending on the application, may also contribute to vertical privilege escalation.

**Potential Security Impact:**

- Confidentiality violations.
- Unauthorized data modification.
- Privacy breaches.
- Financial losses.
- Exposure of personally identifiable information (PII).
- Regulatory and compliance risks.

### 5. Resource Enumeration

Enumeration involves systematically identifying available resources, accounts, or other application objects.

Predictable object identifiers can increase the risk of resource discovery when authorization controls are missing.

**Security Risks:**

- Exposure of multiple user records.
- Unauthorized information collection.
- Large-scale privacy violations.
- Increased impact of existing access control vulnerabilities.

**Blue Team Perspective:**

Security analysts should investigate unusual resource access patterns, especially when an authenticated account requests numerous unrelated records.

However, enumeration is not always malicious. Legitimate administrative applications and authorized security assessments may generate similar activity.

Investigation context is essential before determining whether an activity represents a security incident.

### 6. Base64 Encoding

Base64 is an encoding scheme that represents binary or textual data using a standardized set of characters.

It is commonly used when transferring data between applications and systems.

**Common applications of Base64:**

- Email attachments.
- Data transmission.
- API communication.
- Embedded media.
- Representing binary information as text.

**Basic encoding example:**

```bash
echo -n "Hello" | base64
```

Output:

```text
SGVsbG8=
```

**Basic decoding example:**

```bash
echo "SGVsbG8=" | base64 -d
```

Output:

```text
Hello
```

These examples use generic text for educational purposes.

**Encoding vs. Encryption vs. Hashing:**

| Technique | Purpose | Reversible |
|---|---|---|
| Encoding | Changes the representation of data. | Yes |
| Encryption | Protects data confidentiality using cryptographic keys. | Yes, with appropriate key material |
| Hashing | Produces a fixed-length representation for verification and related purposes. | Not designed to be reversible |

**Important Security Concept:**

Base64 is not encryption and does not provide confidentiality or access control.

Encoding an object identifier does not prevent unauthorized resource access when the underlying authorization checks are missing.

### 7. Predictable Identifiers and UUIDs

Applications may use different types of identifiers to reference internal resources.

**Common identifier types:**

| Identifier Type | Description |
|---|---|
| Sequential Identifier | A numeric identifier assigned in a predictable sequence. |
| Encoded Identifier | An identifier represented using an encoding scheme. |
| UUID | Universally Unique Identifier used to distinguish resources. |
| Random Identifier | An identifier generated using random or unpredictable values. |

Unpredictable identifiers can make resource discovery more difficult.

However, they do not resolve authorization vulnerabilities by themselves.

**Security Through Obscurity:**

Relying on hidden, encoded, or difficult-to-guess identifiers is not a substitute for proper security controls.

Even when an identifier is difficult to discover, the application must verify whether the requesting user is authorized to access the corresponding resource.

### 8. Client-Side vs. Server-Side Authorization

Authorization controls must be enforced within trusted application components.

| Control Type | Description |
|---|---|
| Client-Side Control | Security-related restrictions implemented in the browser or client application. |
| Server-Side Control | Permission checks enforced by the application server. |

**Client-Side Security Limitations:**

- Browser-based restrictions can be modified or bypassed.
- Hidden interface elements do not guarantee restricted access.
- Client-provided values cannot automatically be trusted.
- JavaScript-based restrictions alone are insufficient.

**Secure Authorization Workflow:**

```text
Incoming Request
       |
       v
Verify User Identity
       |
       v
Identify Requested Resource
       |
       v
Validate Access Permissions
       |
       v
Allow or Deny Access
       |
       v
Record Security-Relevant Activity
```

**Server-Side Security Requirements:**

- Verify the authenticated user's identity.
- Validate resource ownership or assigned permissions.
- Enforce authorization for every protected request.
- Deny unauthorized access by default.
- Record relevant security events.
- Avoid exposing sensitive information in error responses.

### 9. Practical Lab Investigation

The practical scenario involved assessing access control within a simulated subscriber portal.

The exercise illustrated how a valid login session can still lead to unauthorized information disclosure when resource-level permissions are not enforced.

**Practical learning focus:**

- Understanding authenticated user sessions.
- Examining application resource references.
- Identifying missing authorization checks.
- Understanding unauthorized data exposure.
- Evaluating the limitations of identifier obfuscation.
- Identifying appropriate access control improvements.

**Security Lessons:**

A successful login does not guarantee that subsequent resource requests are properly authorized.

Effective application security requires authorization checks at the individual resource level.

All practical activities are restricted to the authorized TryHackMe training environment.

Challenge-specific identifiers, credentials, private records, and flags are intentionally excluded from this documentation.

### 10. IDOR Detection and Security Monitoring

IDOR-related activity can be challenging to detect because individual requests may appear similar to legitimate application traffic.

Security analysts should correlate application activity with user identity, resource ownership, and authorization decisions.

**Potential detection indicators:**

- An account requesting resources belonging to unrelated users.
- Unusual volumes of resource access.
- Repeated access to different object identifiers.
- Unexpected access to sensitive records.
- Abnormal data retrieval patterns.
- Access inconsistent with assigned user permissions.
- Repeated authorization failures.

**Important Log Sources:**

| Log Source | Purpose |
|---|---|
| Web Server Access Logs | Review incoming web requests. |
| Application Logs | Investigate application actions and resource access. |
| Authentication Logs | Identify authenticated user sessions. |
| Authorization Logs | Review access permission decisions. |
| API Gateway Logs | Investigate API requests and resource access. |
| SIEM | Correlate security events across multiple sources. |

**Important Investigation Consideration:**

An HTTP success response does not necessarily mean the underlying resource access was authorized.

Effective detection requires understanding which user accessed a resource and whether that access was permitted.

## 🛡️ Blue Team / SOC Analyst Perspective

IDOR vulnerabilities are important for SOC Analysts because improper access control can result in unauthorized information disclosure without obvious authentication failures.

Understanding resource-level authorization helps analysts investigate potential data breaches and suspicious application activity.

**Important Monitoring and Investigation Activities:**

- Monitor web application access logs.
- Investigate unusual resource access patterns.
- Review authenticated user activity.
- Identify potential horizontal privilege escalation.
- Investigate unauthorized access to sensitive information.
- Monitor abnormal data retrieval activity.
- Correlate user sessions with requested resources.
- Review application authorization decisions.
- Assess the potential impact of exposed customer information.
- Document investigation findings and supporting evidence.

**Security Recommendations:**

- Enforce server-side authorization for every protected resource.
- Implement resource ownership verification.
- Apply the principle of least privilege.
- Use appropriate role-based access controls.
- Adopt a deny-by-default authorization policy.
- Avoid relying on encoded or hidden identifiers.
- Use unpredictable identifiers as an additional defensive measure.
- Maintain centralized application security logging.
- Monitor unusual resource access activity.
- Conduct regular authorized access control assessments.
- Implement appropriate rate-limiting controls.
- Protect sensitive customer and organizational information.

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- Insecure Direct Object Reference vulnerabilities.
- Authentication and authorization.
- URL parameters and object identifiers.
- Broken Access Control.
- Horizontal and vertical privilege escalation.
- Resource enumeration.
- Base64 encoding and decoding.
- Differences between encoding, encryption, and hashing.
- Predictable and unpredictable identifiers.
- Client-side security limitations.
- Server-side authorization.
- Unauthorized information disclosure.
- IDOR detection and security monitoring.
- Web application security from a Blue Team perspective.

## 🛠️ Tools & Technologies

- TryHackMe
- TryHackMe AttackBox
- Target Virtual Machine
- Web Browser
- URL Parameter Analysis
- HTTP Protocol
- Base64 Encoding
- Linux Terminal
- CyberChef

**Additional defensive technologies studied conceptually:**

- Security Information and Event Management (SIEM)
- Role-Based Access Control (RBAC)
- Application Security Logging
- API Gateway Monitoring
- Access Control Lists (ACLs)
- OWASP Top 10

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1871" height="916" alt="image" src="https://github.com/user-attachments/assets/8b1cbde8-a3e6-4705-8bc6-f2d5bfdb6529" />

<img width="1863" height="911" alt="image" src="https://github.com/user-attachments/assets/09932ff6-bd79-4560-b930-cb87255a9b5a" />

## 📈 Skills Developed

- IDOR Vulnerability Fundamentals
- Web Application Security
- Access Control Analysis
- Authentication and Authorization
- URL Parameter Analysis
- Resource Enumeration Awareness
- Base64 Encoding and Decoding
- Privilege Escalation Awareness
- Information Exposure Assessment
- Application Security Monitoring
- Secure Authorization Concepts
- Security Risk Assessment
- Blue Team Fundamentals

## 📝 Personal Reflection

Day 9 helped me understand how improper authorization can create serious security vulnerabilities even when an application requires users to authenticate successfully.

I learned that authentication and authorization serve different purposes and that both are necessary for protecting application resources.

The practical scenario highlighted how missing resource-level permission checks can expose sensitive user information.

I also explored Base64 encoding and learned why encoding or hiding object identifiers does not resolve the underlying access control vulnerability.

From a Blue Team and SOC Analyst perspective, this session helped me understand the importance of monitoring authenticated user activity, investigating unusual resource access patterns, and correlating application logs with authorization decisions.

I learned that effective web application security requires server-side authorization, appropriate access controls, secure application design, and continuous security monitoring.

I will continue improving my practical cybersecurity knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 9 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written for educational and portfolio purposes. All practical activities are restricted to authorized training environments. No challenge flags, credentials, private user information, or proprietary room answers are published.*
