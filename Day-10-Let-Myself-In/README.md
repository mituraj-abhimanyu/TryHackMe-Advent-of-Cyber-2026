# 🎄 Day 10 – Let Myself In

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red)
![Day](https://img.shields.io/badge/Day-10-blue)
![Category](https://img.shields.io/badge/Category-SQL%20Injection-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 10
- **Room Name:** Let Myself In
- **Category:** SQL Injection (SQLi)
- **Difficulty:** Easy (Beginner Level)
- **Learning Focus:** Web Security, Database Security & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp

## 🎯 Learning Objectives

The objective of this room was to understand SQL Injection vulnerabilities, explore how insecure database queries can compromise authentication mechanisms, and learn appropriate defensive security practices.

**Key learning objectives:**

- Understand authentication bypass vulnerabilities.
- Learn the fundamentals of SQL Injection.
- Understand how web applications interact with databases.
- Recognize the risks of insecure user input handling.
- Understand SQL query manipulation.
- Explore authentication bypass within an authorized lab environment.
- Learn how parameterized queries prevent SQL Injection.
- Understand SQL Injection from a Blue Team and SOC Analyst perspective.

## 📚 Topics Covered

### 1. Understanding Databases

A database is an organized collection of information that allows applications to store, retrieve, update, and manage data efficiently.

Modern web applications commonly use databases to manage application information.

**Common information stored in databases:**

- User account information.
- Password hashes.
- Customer records.
- Financial information.
- Product information.
- Transaction records.
- Application configuration.
- Administrative account information.

**Examples of relational database management systems:**

- MySQL
- PostgreSQL
- Microsoft SQL Server
- SQLite
- Oracle Database

**Security Importance:**

Databases often contain sensitive organizational and customer information. Improper database security can lead to unauthorized access, information disclosure, and data modification.

### 2. Structured Query Language (SQL)

SQL stands for Structured Query Language.

It is used to communicate with relational databases and perform operations on stored information.

**Common SQL commands:**

| Command | Purpose |
|---|---|
| SELECT | Retrieves information from a database. |
| INSERT | Adds new records to a table. |
| UPDATE | Modifies existing records. |
| DELETE | Removes records from a table. |
| CREATE | Creates database objects. |
| ALTER | Modifies the structure of database objects. |
| DROP | Removes database objects. |

**Basic SQL query example:**

```sql
SELECT product_name, price
FROM products
WHERE category = 'Books';
```

This query retrieves product names and prices for products belonging to the Books category.

The example uses fictional application data for educational purposes.

**Important SQL concepts:**

- Tables.
- Rows and columns.
- Database records.
- Query conditions.
- Logical operators.
- String values.
- SQL comments.

Understanding SQL fundamentals helps cybersecurity professionals recognize how applications communicate with databases.

### 3. Web Application and Database Communication

Web applications frequently communicate with backend databases to retrieve and process information.

**Basic application workflow:**

```text
User Input
    |
    v
Web Application
    |
    v
Backend Application Logic
    |
    v
Database Query
    |
    v
Database Response
    |
    v
Application Response
```

**Common database-driven application features:**

- User authentication.
- Product searches.
- Account management.
- Customer dashboards.
- Online transactions.
- Content management.

**Security Importance:**

User input must be handled securely before it is used in database operations.

Applications should maintain a clear separation between executable database instructions and untrusted input.

### 4. Authentication Bypass

Authentication bypass occurs when an application allows access to protected functionality without properly verifying a user's identity.

**Common causes of authentication bypass:**

- Weak or default credentials.
- Improper authentication logic.
- Missing authentication checks.
- Insecure session management.
- Improper token validation.
- SQL Injection vulnerabilities.

**Potential Security Impact:**

- Unauthorized account access.
- Administrative account compromise.
- Exposure of sensitive information.
- Unauthorized application operations.
- Financial and reputational damage.

**Authentication vs. Authorization:**

| Concept | Description |
|---|---|
| Authentication | Verifies the identity of a user. |
| Authorization | Determines which resources or actions a user is permitted to access. |

Authentication and authorization must both be implemented securely to protect application resources.

### 5. Understanding SQL Injection (SQLi)

SQL Injection is a web application vulnerability that occurs when untrusted input is interpreted as part of an executable SQL statement.

This can allow an attacker to interfere with the intended behavior of database queries.

**Common causes of SQL Injection:**

- Unsafe construction of SQL statements.
- Direct concatenation of user input into queries.
- Missing parameterized queries.
- Improper input handling.
- Insecure application development practices.

**Potential consequences:**

- Authentication bypass.
- Unauthorized database access.
- Sensitive information disclosure.
- Unauthorized modification of database records.
- Data loss.
- Application compromise.

The actual impact depends on the application's architecture, database permissions, and existing security controls.

**Why is SQL Injection dangerous?**

SQL Injection can affect the confidentiality, integrity, and availability of application data.

It is a widely recognized application security vulnerability associated with the Injection category of the OWASP Top 10.

### 6. SQL Query Logic and Manipulation

SQL statements use conditions and logical operators to determine which database records should be returned or modified.

**Common SQL logical operators:**

| Operator | Purpose |
|---|---|
| AND | Requires multiple conditions to be true. |
| OR | Requires at least one condition to be true. |
| NOT | Reverses a logical condition. |

**Tautology:**

A tautology is a logical expression that always evaluates to true.

**SQL Comments:**

SQL comments allow developers to include explanatory text that is ignored during query execution.

Comment syntax depends on the database management system.

**Security Importance:**

When an application constructs SQL statements insecurely, untrusted input may interfere with query conditions and alter the intended application logic.

This is particularly dangerous in authentication-related database operations.

Challenge-specific injection payloads and exact lab solutions are intentionally excluded from this documentation.

### 7. Vulnerable SQL Queries

A vulnerable SQL query may be created when an application combines untrusted user input directly with SQL instructions.

**Characteristics of insecure query construction:**

- Direct string concatenation.
- Untrusted input included in executable SQL.
- Missing separation between code and data.
- Excessive database account permissions.
- Inadequate error handling.

**Potential risks:**

- Unexpected query behavior.
- Unauthorized information retrieval.
- Authentication logic manipulation.
- Exposure of internal database information.
- Unauthorized database operations.

**Important Security Concept:**

Input validation alone should not be considered a complete defense against SQL Injection.

Applications should use parameterized queries and secure database access mechanisms.

### 8. Parameterized Queries and Prepared Statements

Parameterized queries provide a secure way to execute database operations by separating SQL instructions from input values.

Instead of inserting user-controlled values directly into SQL statements, applications use placeholders and bind values separately.

**Secure query example using Python and SQLite:**

```python
import sqlite3

connection = sqlite3.connect("application.db")
cursor = connection.cursor()

username = input("Enter username: ")

cursor.execute(
    "SELECT id, username FROM users WHERE username = ?",
    (username,)
)

result = cursor.fetchone()

connection.close()
```

This example demonstrates parameter binding for a database lookup. It is not a complete authentication implementation.

**Benefits of parameterized queries:**

- Separates executable SQL from user input.
- Prevents input from changing the intended query structure.
- Reduces SQL Injection risks.
- Improves secure database interaction.
- Supports secure application development practices.

**Vulnerable vs. Secure Query Construction:**

| Vulnerable Approach | Secure Approach |
|---|---|
| Direct string concatenation. | Parameter binding. |
| Input may alter query structure. | Input is processed as a value. |
| Increased SQL Injection risk. | Strong protection against SQL Injection. |
| Unsafe handling of untrusted data. | Clear separation between code and data. |

**Important Security Practice:**

Passwords should be stored using appropriate password hashing algorithms, such as Argon2id or bcrypt, rather than plaintext.

Authentication should retrieve the relevant account securely and verify the submitted password using a trusted password verification function.

### 9. Common Types of SQL Injection

The following SQL Injection classifications provide additional theoretical knowledge beyond the main practical exercise.

| Type | Description |
|---|---|
| In-Band SQL Injection | Information is returned through the same communication channel used for the injection. |
| Error-Based SQL Injection | Database error messages may reveal internal information. |
| UNION-Based SQL Injection | Insecure queries may be manipulated to combine additional query results. |
| Blind SQL Injection | Information may be inferred from application behavior without directly displaying database results. |
| Boolean-Based Blind SQL Injection | Differences in application responses may reveal information about query conditions. |
| Time-Based Blind SQL Injection | Differences in response timing may indicate database behavior. |
| Out-of-Band SQL Injection | Information may be transferred through a separate communication channel. |

**Security Importance:**

Different SQL Injection techniques may produce different patterns in application, database, and network logs.

Security analysts should understand these classifications to support investigation and detection activities.

### 10. Practical Lab Investigation

The practical exercise involved an intentionally vulnerable banking portal in a browser-based training environment.

A query preview feature demonstrated the relationship between application input and backend database logic.

**Practical learning activities:**

- Examining the simulated authentication interface.
- Observing how input affects database queries.
- Understanding the underlying authentication weakness.
- Assessing the security impact of improper query construction.
- Reviewing insecure and secure database query approaches.
- Identifying appropriate remediation measures.

**Security Lessons:**

The exercise demonstrated how an application-level vulnerability can undermine an authentication mechanism even when a login interface is present.

Secure authentication requires more than collecting usernames and passwords. The underlying application logic and database interactions must also be protected.

All practical activities are restricted to the authorized TryHackMe training environment.

Challenge-specific payloads, credentials, dashboard contents, flags, and exact answers are intentionally excluded.

### 11. SQL Injection Detection and Security Monitoring

SQL Injection attempts may generate unusual patterns in web application, database, and network activity.

Security analysts should correlate multiple sources of evidence to identify potentially malicious behavior.

**Potential detection indicators:**

- Unexpected SQL-related characters in application input.
- Unusual query conditions.
- Repeated database syntax errors.
- Abnormal authentication behavior.
- Unexpected administrative account access.
- Unusual database query volumes.
- Abnormal application response patterns.
- Suspicious database error messages.
- Unexpected retrieval of sensitive information.

**Important Log Sources:**

| Log Source | Purpose |
|---|---|
| Web Server Access Logs | Review incoming HTTP requests. |
| Application Logs | Investigate application behavior and errors. |
| Database Audit Logs | Monitor database operations and access activity. |
| Authentication Logs | Investigate suspicious login events. |
| Web Application Firewall Logs | Identify potentially malicious request patterns. |
| SIEM | Correlate security events across multiple sources. |

**Important Investigation Consideration:**

Unusual characters, database errors, or HTTP error responses do not independently confirm SQL Injection.

Analysts should evaluate the request context, application behavior, authentication activity, and database evidence before classifying an event as malicious.

### 12. SQL Injection Prevention

Preventing SQL Injection requires secure application development and appropriate defensive security controls.

**Important prevention techniques:**

- Use parameterized queries.
- Use prepared statements.
- Validate input according to expected formats.
- Apply secure database access libraries.
- Implement the principle of least privilege.
- Protect sensitive database information.
- Avoid exposing detailed database errors to users.
- Conduct secure code reviews.
- Perform regular authorized security assessments.
- Maintain application and database security updates.

**Defense-in-Depth Approach:**

```text
Secure Application Design
           |
           v
Input Validation
           |
           v
Parameterized Queries
           |
           v
Least-Privilege Database Access
           |
           v
Security Logging and Monitoring
           |
           v
Incident Detection and Response
```

A Web Application Firewall can provide an additional layer of protection, but it should not replace secure query construction.

## 🛡️ Blue Team / SOC Analyst Perspective

SQL Injection is an important vulnerability for SOC Analysts because it can result in authentication bypass, unauthorized information disclosure, and database compromise.

Understanding SQL Injection helps security analysts identify suspicious application activity and investigate potential web application attacks.

**Important Monitoring and Investigation Activities:**

- Monitor suspicious HTTP requests.
- Review web application access logs.
- Investigate unusual database errors.
- Identify abnormal authentication activity.
- Monitor unexpected administrative account access.
- Review database audit logs.
- Investigate suspicious data retrieval patterns.
- Analyze Web Application Firewall alerts.
- Correlate application and database security events.
- Assess the potential impact of unauthorized data access.
- Document investigation findings and supporting evidence.

**Security Recommendations:**

- Enforce parameterized queries throughout applications.
- Implement secure authentication mechanisms.
- Store passwords using secure password hashing algorithms.
- Apply least-privilege database permissions.
- Validate user input appropriately.
- Implement secure error handling.
- Maintain centralized application and database logging.
- Deploy Web Application Firewalls where appropriate.
- Monitor unusual database activity.
- Conduct regular secure code reviews.
- Perform authorized vulnerability assessments.
- Educate developers about secure coding practices.
- Maintain appropriate incident response procedures.

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- Database security fundamentals.
- Structured Query Language (SQL).
- Web application and database communication.
- Authentication bypass vulnerabilities.
- SQL Injection fundamentals.
- SQL query logic and manipulation.
- Logical operators and SQL comments.
- Insecure database query construction.
- Parameterized queries and prepared statements.
- Secure user input handling.
- Common SQL Injection classifications.
- Database access control.
- SQL Injection detection and prevention.
- Web application security from a Blue Team and SOC Analyst perspective.

## 🛠️ Tools & Technologies

- TryHackMe
- TryHackMe Browser-Based Interactive Lab
- Web Browser
- SQL
- SQL Query Preview Interface
- Relational Database Concepts
- Parameterized Queries
- Authentication Security
- Secure Database Query Construction

**Additional technologies studied conceptually:**

- MySQL
- PostgreSQL
- SQLite
- Python Database API
- Web Application Firewall (WAF)
- Security Information and Event Management (SIEM)
- Database Audit Logging
- OWASP Top 10

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1857" height="915" alt="image" src="https://github.com/user-attachments/assets/408848d1-d2ce-4ac8-b690-f25d48856b3d" />
<img width="1873" height="912" alt="image" src="https://github.com/user-attachments/assets/10594a53-ac08-4887-b3dd-f470f0f0b3a6" />


## 📈 Skills Developed

- SQL Fundamentals
- Database Security Fundamentals
- SQL Injection Awareness
- Web Application Security
- Authentication Security
- Authentication Bypass Analysis
- SQL Query Analysis
- Secure Input Handling
- Parameterized Query Fundamentals
- Secure Coding Awareness
- Web Attack Detection
- Database Security Monitoring
- Security Risk Assessment
- Blue Team Fundamentals

## 📝 Personal Reflection

Day 10 helped me understand how insecure database queries can introduce serious vulnerabilities in web applications.

I learned that authentication mechanisms may become ineffective when applications fail to handle user input securely. Understanding SQL query logic provided useful insight into how database-related vulnerabilities can affect application security.

The practical scenario demonstrated the relationship between insecure query construction and authentication bypass within an authorized training environment.

I also explored parameterized queries and learned why separating executable SQL instructions from user-controlled values is essential for preventing SQL Injection.

From a Blue Team and SOC Analyst perspective, this session helped me understand the importance of monitoring suspicious web requests, reviewing database activity, investigating unusual authentication behavior, and correlating security events.

I learned that effective SQL Injection prevention requires secure coding practices, appropriate database permissions, security monitoring, and defense-in-depth controls.

I will continue improving my practical cybersecurity knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 10 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written for educational and portfolio purposes. All practical activities are restricted to authorized training environments. No challenge flags, credentials, exact injection payloads, sensitive database information, or proprietary room answers are published.*
