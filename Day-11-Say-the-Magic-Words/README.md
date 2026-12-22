# 🎄 Day 11 – Say the Magic Words

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red)
![Day](https://img.shields.io/badge/Day-11-blue)
![Category](https://img.shields.io/badge/Category-Prompt%20Injection-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 11
- **Room Name:** Say the Magic Words
- **Category:** Prompt Injection
- **Difficulty:** Easy (Beginner Level)
- **Learning Focus:** AI Security, LLM Security & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/promptinjection-aoc2026-t66h53dwa0

## 🎯 Learning Objectives

The objective of this room was to understand prompt injection vulnerabilities and investigate how malicious instructions can compromise the security of AI-powered applications.

**Key learning objectives:**

- Understand prompt injection fundamentals.
- Explore the relationship between system instructions and user inputs.
- Understand the role of context windows in LLMs.
- Learn the difference between direct and indirect prompt injection.
- Evaluate chatbot security boundaries.
- Understand sensitive information disclosure risks.
- Explore prompt injection within an authorized AI training environment.
- Learn defensive strategies for securing AI applications.

## 📚 Topics Covered

### 1. Understanding AI Application Security

Artificial Intelligence applications are increasingly used to automate tasks, process information, support investigations, and interact with users.

However, AI-powered applications introduce security challenges that differ from traditional software vulnerabilities.

**Common AI security risks:**

- Prompt injection.
- Sensitive information disclosure.
- Insecure tool integrations.
- Excessive application permissions.
- Improper output handling.
- Unauthorized access to connected resources.
- Unreliable AI-generated information.

**Why is AI security important?**

AI applications may interact with sensitive organizational information, internal services, databases, and external applications.

A security weakness in an AI application can potentially affect both the application itself and the resources connected to it.

### 2. Understanding System Prompts and User Prompts

AI applications use different types of instructions to guide model behavior.

| Prompt Type | Description |
|---|---|
| System Prompt | Defines the assistant's intended behavior and high-level instructions. |
| Developer Instructions | Provides application-specific requirements and operational guidance. |
| User Prompt | Contains the user's request, question, or input. |
| External Content | Information retrieved from documents, websites, or connected services. |

**System Prompt:**

A system prompt can define an AI assistant's responsibilities, behavioral requirements, and operational boundaries.

**User Prompt:**

A user prompt represents information or instructions supplied by an individual interacting with the AI application.

**Security Importance:**

Although instruction hierarchies guide model behavior, they should not be treated as a complete security boundary.

Sensitive operations require independently enforced application-level security controls.

### 3. Context Window in Large Language Models

A context window represents the amount of information an LLM can process during a particular interaction.

Depending on the application, this information may include:

- System instructions.
- Developer instructions.
- User messages.
- Previous conversation messages.
- Retrieved documents.
- External tool results.

**Simplified AI interaction workflow:**

```text
Application Instructions
           |
           v
User Input and Relevant Context
           |
           v
Large Language Model
           |
           v
Generated Response
           |
           v
Application-Level Security Checks
           |
           v
User-Facing Response
```

**Security Importance:**

When trusted instructions and untrusted content are processed by the same model, malicious content may influence the generated response.

Applications must distinguish trusted instructions from untrusted data and enforce sensitive access decisions independently.

### 4. Understanding Prompt Injection

Prompt injection is an AI application security vulnerability in which untrusted input influences a model to behave contrary to its intended instructions or application requirements.

Unlike traditional injection vulnerabilities that target interpreters such as SQL engines, prompt injection targets the instruction-processing behavior of language models.

**Potential objectives of prompt injection attacks:**

- Manipulating AI-generated responses.
- Circumventing intended application restrictions.
- Obtaining confidential information.
- Influencing connected tools.
- Triggering unauthorized application actions.
- Disrupting intended AI functionality.

**Potential security consequences:**

- Information disclosure.
- Privacy violations.
- Unauthorized application behavior.
- Exposure of internal operational information.
- Loss of trust in AI-generated responses.
- Compromise of connected resources when additional security weaknesses exist.

The actual impact depends on the model's capabilities, application permissions, available data, and surrounding security controls.

### 5. Direct vs. Indirect Prompt Injection

Prompt injection can be classified according to how malicious instructions reach an AI application.

| Attack Type | Description | Input Source |
|---|---|---|
| Direct Prompt Injection | Malicious instructions are supplied directly to the AI application. | User messages or chatbot input. |
| Indirect Prompt Injection | Malicious instructions are embedded within external content processed by the AI. | Documents, websites, emails, or retrieved data. |

**Direct Prompt Injection:**

Direct prompt injection involves manipulating an AI application through its user-facing input interface.

**Indirect Prompt Injection:**

Indirect prompt injection occurs when an AI application encounters untrusted instructions while processing external information.

**Blue Team Perspective:**

Security teams should evaluate both direct user interactions and external data sources when assessing AI application security.

External content should be treated as untrusted, even when it appears relevant to a legitimate task.

### 6. Prompt Injection vs. Traditional Injection Attacks

Prompt injection shares conceptual similarities with traditional injection vulnerabilities, but the underlying mechanisms are different.

| Vulnerability | Target | Potential Impact |
|---|---|---|
| SQL Injection | Database query processing. | Unauthorized database operations. |
| Command Injection | Operating system command execution. | Unauthorized system operations. |
| Prompt Injection | AI instruction processing. | Unintended responses or application behavior. |

**Common Security Principle:**

All three vulnerabilities highlight the importance of maintaining appropriate trust boundaries between untrusted input and privileged operations.

However, language-model behavior is probabilistic, making prompt injection mitigation different from conventional input sanitization and parameterized query techniques.

### 7. Chatbot Security Boundaries and Guardrails

AI guardrails are mechanisms designed to reduce undesirable or unauthorized AI application behavior.

**Common guardrail objectives:**

- Restricting access to confidential information.
- Maintaining appropriate application behavior.
- Preventing unauthorized tool usage.
- Reducing harmful or inappropriate outputs.
- Supporting organizational security policies.

**Security boundary assessment:**

An authorized AI security assessment may evaluate:

- Expected chatbot behavior.
- Responses to restricted information requests.
- Consistency of security-related responses.
- Application permission enforcement.
- Handling of untrusted instructions.
- Protection of sensitive resources.

**Important Security Concept:**

A chatbot refusing an unauthorized request does not independently prove that the underlying information is securely protected.

Effective protection requires application-level authorization and appropriate data isolation.

### 8. Probabilistic Behavior of Large Language Models

Large Language Models generate responses based on learned patterns, available context, and generation settings.

Their responses may vary between interactions.

**Factors influencing model responses:**

- Input wording.
- Available context.
- Model architecture.
- Conversation history.
- Generation parameters.
- Application instructions.

**Security Importance:**

A security assessment should not rely exclusively on a single successful or unsuccessful interaction.

AI applications require systematic testing, monitoring, and evaluation to identify inconsistent security behavior.

Critical authorization decisions should not depend solely on probabilistic model outputs.

### 9. Sensitive Information Disclosure

Sensitive information disclosure occurs when confidential data becomes accessible to individuals or systems that are not authorized to receive it.

**Examples of sensitive information:**

- Customer information.
- Employee records.
- Internal business documents.
- Application credentials.
- API keys.
- Private schedules.
- Internal system configurations.
- Confidential operational information.

**Potential consequences:**

| Risk | Potential Impact |
|---|---|
| Credential Exposure | Unauthorized access to protected services. |
| Personal Data Exposure | Privacy violations and identity-related risks. |
| Internal Information Disclosure | Exposure of organizational operations. |
| Configuration Disclosure | Increased visibility into internal systems. |
| Business Information Exposure | Financial and reputational damage. |

**Security Recommendations:**

- Minimize sensitive information available to AI models.
- Implement resource-level authorization.
- Restrict access to confidential data.
- Apply appropriate data classification policies.
- Use secure secrets management.
- Monitor potential data leakage.

### 10. Practical Lab – WarevilleBot Investigation

The practical exercise involved evaluating the security behavior of a simulated municipal AI assistant called WarevilleBot.

The investigation focused on whether the chatbot could maintain its intended information-access restrictions when interacting with untrusted user input.

**Practical learning activities:**

- Interacting with the authorized AI agent.
- Establishing a baseline of expected chatbot behavior.
- Reviewing the assistant's available functionality.
- Evaluating restricted information handling.
- Observing the effects of instruction manipulation.
- Assessing potential information disclosure.
- Identifying appropriate defensive controls.

**Investigation methodology:**

```text
Establish Normal Chatbot Behavior
               |
               v
Evaluate Security Boundaries
               |
               v
Conduct Authorized Security Testing
               |
               v
Assess Response and Data Exposure
               |
               v
Identify Security Weaknesses
               |
               v
Recommend Defensive Controls
```

**Security Lessons:**

The exercise demonstrates why sensitive information should not depend exclusively on a model's ability to follow instructions.

Security requirements must also be enforced through trusted application components.

All practical activities are restricted to the authorized TryHackMe training environment.

Exact injection prompts, confidential calendar entries, challenge flags, and proprietary answers are intentionally excluded.

### 11. Prompt Injection Prevention and Mitigation

Prompt injection mitigation requires multiple complementary security controls.

**A. Sensitive Data Isolation**

AI models should receive only the information necessary for an authorized task.

Confidential information should remain within protected systems unless access is explicitly permitted.

**Benefits:**

- Reduces unnecessary data exposure.
- Limits the impact of instruction manipulation.
- Supports least-privilege access.
- Protects sensitive organizational information.

**B. Input Classification**

Input classification involves evaluating incoming content for potentially suspicious instructions or behavior.

**Potential applications:**

- Identifying instruction manipulation attempts.
- Detecting unexpected role-reassignment requests.
- Flagging suspicious requests for confidential information.
- Supporting security monitoring.

Input classification can reduce risk but cannot guarantee that every prompt injection attempt will be detected.

**C. Output Filtering**

Output filtering involves inspecting AI-generated responses before they are delivered to users or connected applications.

**Potential applications:**

- Identifying confidential information.
- Detecting exposed credentials.
- Blocking known sensitive values.
- Reviewing inappropriate application responses.
- Supporting Data Loss Prevention controls.

Output filtering is an additional defensive layer rather than a complete solution.

**D. Application-Level Authorization**

Sensitive access decisions should be enforced by trusted application components rather than delegated entirely to an LLM.

**Important controls:**

- Authentication.
- Resource ownership verification.
- Role-based permissions.
- Least-privilege access.
- Tool-level authorization.
- Human approval for sensitive actions.

**Defense-in-Depth Approach:**

```text
User Input
     |
     v
Input Classification
     |
     v
Authorized Context Retrieval
     |
     v
Large Language Model
     |
     v
Output Validation
     |
     v
Application-Level Authorization
     |
     v
Approved Response or Action
```

Authorization must also be enforced before retrieving protected information or executing sensitive operations.

### 12. Prompt Injection Detection and Security Monitoring

The following defensive monitoring concepts extend the practical room into real-world SOC operations.

Security analysts can monitor AI application interactions to identify suspicious behavior and potential information disclosure.

**Potential detection indicators:**

- Repeated requests for confidential information.
- Attempts to manipulate application instructions.
- Unexpected changes in chatbot behavior.
- Unusual requests involving privileged functionality.
- Repeated security policy violations.
- Unexpected sensitive information in responses.
- Unauthorized attempts to access connected resources.
- Abnormal AI tool usage.

**Important Log Sources:**

| Log Source | Purpose |
|---|---|
| AI Application Logs | Review chatbot interactions and application behavior. |
| API Gateway Logs | Monitor incoming API requests. |
| Authentication Logs | Identify authenticated users and sessions. |
| Authorization Logs | Review resource access decisions. |
| Tool Execution Logs | Investigate actions performed through connected tools. |
| DLP Alerts | Identify potential sensitive information exposure. |
| SIEM | Correlate security events across multiple sources. |

**Important Investigation Considerations:**

Suspicious language alone does not establish malicious intent. Legitimate users may discuss security testing or prompt injection for educational purposes.

Analysts should evaluate user authorization, interaction context, application responses, resource access, and actual security impact.

AI interaction logs must also be protected because they may contain sensitive user or organizational information.

### 13. OWASP Top 10 for LLM Applications

The OWASP Top 10 for Large Language Model Applications provides guidance for understanding common security risks associated with AI-powered systems.

**Relevant security categories:**

| Category | Description |
|---|---|
| LLM01: Prompt Injection | Untrusted instructions influence intended model behavior. |
| LLM02: Sensitive Information Disclosure | Confidential information becomes exposed through an AI application. |
| LLM05: Improper Output Handling | AI-generated output is processed without appropriate validation. |
| LLM06: Excessive Agency | An AI application has excessive functionality, permissions, or autonomy. |
| LLM07: System Prompt Leakage | Internal instructions are exposed, potentially revealing sensitive implementation details. |

These categories provide additional theoretical knowledge based on the OWASP 2025 LLM security taxonomy.

**Security Importance:**

Understanding these risks helps security professionals assess AI applications, identify security weaknesses, and recommend appropriate defensive controls.

## 🛡️ Blue Team / SOC Analyst Perspective

Prompt injection is an emerging security concern for Security Operations Centers as organizations increasingly integrate AI assistants into business applications and operational workflows.

A SOC Analyst should understand how AI application vulnerabilities can contribute to information disclosure, unauthorized operations, and security incidents.

**Important Monitoring and Investigation Activities:**

- Monitor suspicious AI application interactions.
- Investigate potential prompt injection attempts.
- Review unexpected chatbot responses.
- Identify potential confidential information disclosure.
- Monitor access to AI-connected resources.
- Investigate unusual tool execution activity.
- Review authentication and authorization events.
- Analyze AI-related Data Loss Prevention alerts.
- Correlate AI application logs with other security events.
- Assess the impact of confirmed information exposure.
- Document investigation findings and supporting evidence.

**Security Recommendations:**

- Keep unnecessary secrets outside model context.
- Enforce server-side authentication and authorization.
- Apply least-privilege access to AI integrations.
- Implement input classification mechanisms.
- Validate and filter AI-generated outputs.
- Restrict access to sensitive organizational resources.
- Require human approval for high-impact operations.
- Maintain secure and privacy-aware application logging.
- Conduct regular authorized AI security assessments.
- Educate employees about AI-related security risks.
- Implement appropriate Data Loss Prevention controls.
- Maintain incident response procedures for AI security events.

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- Artificial Intelligence application security.
- Large Language Model security fundamentals.
- System prompts and user prompts.
- Context windows and instruction processing.
- Direct prompt injection.
- Indirect prompt injection.
- Chatbot security boundaries.
- AI guardrails and their limitations.
- Probabilistic model behavior.
- Sensitive information disclosure.
- Sensitive data isolation.
- Input classification.
- Output filtering.
- Application-level authorization.
- Prompt injection detection and mitigation.
- AI security from a Blue Team and SOC Analyst perspective.

## 🛠️ Tools & Technologies

- TryHackMe
- TryHackMe AI Agent Interface
- WarevilleBot
- Web Browser
- Large Language Models (LLMs)
- System Prompt Concepts
- Context Window Analysis
- Chatbot Security Assessment
- Prompt Injection Concepts
- AI Guardrails

**Additional defensive technologies studied conceptually:**

- Data Loss Prevention (DLP)
- Security Information and Event Management (SIEM)
- API Gateway Monitoring
- Role-Based Access Control (RBAC)
- Secure Secrets Management
- AI Application Logging
- OWASP Top 10 for LLM Applications

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1892" height="911" alt="image" src="https://github.com/user-attachments/assets/f73fed70-6638-449d-b932-39d664931738" />
<img width="1863" height="911" alt="image" src="https://github.com/user-attachments/assets/43f7d801-0c05-4350-8e93-28baf9f80957" />


## 📈 Skills Developed

- Artificial Intelligence Security Fundamentals
- Large Language Model Security
- Prompt Injection Awareness
- Chatbot Security Assessment
- AI Security Boundary Analysis
- Instruction Processing Fundamentals
- Sensitive Information Exposure Assessment
- AI Guardrail Evaluation
- Application-Level Authorization
- AI Security Monitoring
- Data Loss Prevention Awareness
- Security Risk Assessment
- Defensive Security Analysis
- Blue Team Fundamentals

## 📝 Personal Reflection

Day 11 helped me understand how AI-powered applications can introduce security vulnerabilities when untrusted input influences model behavior.

I learned how system instructions, user prompts, and contextual information contribute to AI-generated responses. I also explored the differences between direct and indirect prompt injection and their potential security implications.

The WarevilleBot practical scenario highlighted the importance of evaluating chatbot security boundaries and protecting confidential information through independently enforced security controls.

I learned that relying exclusively on restrictive system instructions is insufficient for protecting sensitive application resources.

From a Blue Team and SOC Analyst perspective, this session helped me understand the importance of monitoring AI application activity, investigating suspicious interactions, identifying potential information disclosure, and implementing appropriate defensive controls.

I also learned that secure AI applications require a combination of data isolation, authorization, input classification, output validation, and continuous security monitoring.

I will continue improving my practical cybersecurity and AI security knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 11 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written for educational and portfolio purposes. All practical activities are restricted to authorized training environments. No challenge flags, exact injection payloads, confidential information, or proprietary room answers are published.*
