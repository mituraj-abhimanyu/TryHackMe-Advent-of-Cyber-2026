# 🎄 Day 02 – Key Under the Mat

![TryHackMe](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme)
![Topic](https://img.shields.io/badge/Topic-Password%20Security-blue?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity-green?style=for-the-badge)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 02
- **Room Name:** Key Under the Mat
- **Category:** Password Security
- **Difficulty:** Easy
- **Learning Focus:** Cybersecurity & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12

---

## 🎯 Learning Objectives

The objective of this room was to understand password security and learn how weak passwords can expose user accounts to unauthorized access.

Key learning objectives:

- Understand the characteristics of weak and strong passwords.
- Learn common password-based attacks.
- Understand how to create secure passwords.
- Explore password managers and their importance.
- Understand Multi-Factor Authentication (MFA).
- Develop better password security practices.

---

## 📚 Topics Covered

### 1. Understanding Weak Passwords

A weak password is a password that can be easily guessed, predicted, or cracked by an attacker.

Common characteristics of weak passwords include:

- Short passwords.
- Common dictionary words.
- Personal information such as names and birth dates.
- Simple keyboard patterns.
- Reusing the same password across multiple accounts.
- Predictable character substitutions.

**Why are weak passwords dangerous?**

Weak passwords make it easier for attackers to gain unauthorized access to user accounts and potentially compromise sensitive information.

### 2. Common Password Attacks

Understanding password attacks helps security analysts identify and prevent unauthorized account access.

| Attack Type | Description |
|---|---|
| Brute Force Attack | Systematically attempts possible password combinations. |
| Dictionary Attack | Uses lists of common words and known passwords to guess credentials. |
| Credential Stuffing | Uses previously leaked username and password combinations against other services. |

**Blue Team Perspective:**

Security analysts should monitor suspicious authentication attempts, repeated login failures, unusual login patterns, and signs of compromised credentials.

### 3. Building a Strong Password

A strong password should be:

- Long enough to resist guessing.
- Unpredictable and difficult to guess.
- Unique for every account.
- Free from easily identifiable personal information.

**Important Best Practices:**

1. Prefer long passwords or passphrases.
2. Use randomly generated passwords.
3. Avoid common words and predictable patterns.
4. Never reuse passwords across different services.
5. Avoid sharing passwords with others.

A long, randomly generated password is generally more resistant to guessing attacks than a short, predictable password.

### 4. Password Managers

A password manager is a tool that securely stores and manages passwords.

**Benefits:**

- Generates strong and unique passwords.
- Stores passwords in an encrypted vault.
- Reduces password reuse.
- Helps manage multiple online accounts.
- Makes secure password management easier.

Examples:

- Bitwarden
- KeePass
- 1Password

**Master Password:**

The master password is the main password used to access the password manager's vault. It should be strong, unique, and protected carefully.

### 5. Multi-Factor Authentication (MFA)

Multi-Factor Authentication adds another layer of security to the login process.

It requires users to verify their identity using two or more authentication factors.

**Three Authentication Factor Categories:**

| Factor | Meaning | Example |
|---|---|---|
| Something You Know | Information you remember | Password or PIN |
| Something You Have | An item you possess | Security key or authenticator device |
| Something You Are | A physical characteristic | Fingerprint or face recognition |

**Why MFA Matters:**

Even if an attacker obtains a user's password, an additional authentication factor can help prevent unauthorized access.

MFA significantly improves account security when implemented correctly.

---

## 🛡️ Blue Team / SOC Analyst Perspective

Password security is an important part of identity and access management.

A SOC Analyst should understand how to identify suspicious authentication activity and investigate potential account compromise.

**Important Monitoring Activities:**

- Monitor repeated failed login attempts.
- Identify unusual login patterns.
- Investigate suspicious account access.
- Look for signs of credential stuffing.
- Review authentication alerts.
- Recommend MFA and strong password policies.
- Encourage users to avoid password reuse.

**Security Recommendations:**

- Enforce strong password policies.
- Enable MFA wherever possible.
- Use password managers.
- Monitor authentication logs.
- Implement account lockout and rate-limiting controls appropriately.
- Educate users about phishing and credential theft.

---

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- Weak and strong password characteristics.
- Brute force attacks.
- Dictionary attacks.
- Credential stuffing.
- Secure password creation.
- Password managers and master passwords.
- Multi-Factor Authentication.
- Password protection from a Blue Team perspective.

---

## 🛠️ Tools & Technologies

- TryHackMe
- Password Security Concepts
- Password Managers
- Multi-Factor Authentication
- Authentication Security

---

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1893" height="908" alt="image" src="https://github.com/user-attachments/assets/77326b45-fabc-43c8-9874-4e7ee7165658" />

<img width="1901" height="911" alt="image" src="https://github.com/user-attachments/assets/9e7685bc-0200-4bd2-8ade-d2d08f6df134" />

---

## 📈 Skills Developed

- Password Security Fundamentals
- Authentication Security
- Understanding Password-Based Attacks
- Account Protection
- Security Awareness
- Blue Team Fundamentals

---

## 📝 Personal Reflection

Day 2 helped me understand why password security is a critical part of cybersecurity.

I learned that weak and reused passwords can expose accounts to several types of attacks. I also explored how password managers and Multi-Factor Authentication help strengthen account protection.

From a Blue Team and SOC Analyst perspective, this session highlighted the importance of monitoring authentication activity and identifying suspicious login behavior.

I will continue improving my practical cybersecurity knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 2 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written in my own words for educational and portfolio purposes. No challenge flags, credentials, or proprietary room answers are published.*
