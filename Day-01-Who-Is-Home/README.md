# 🎄 Day 01 – Who's Home?

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Focus Area:** Windows Security & Blue Team  
**Learning Track:** SOC Analyst

## 🎯 Learning Objectives

The objective of this learning session was to understand Windows user account management and how security analysts can monitor account-related activities.

## 📚 Topics Covered

### 1. Windows User Accounts
- Understanding the purpose of user accounts.
- Difference between Standard Users and Administrators.
- Understanding built-in Windows accounts.

### 2. Windows Groups
- Users group
- Administrators group
- Importance of group membership and access privileges.

### 3. Windows Security Monitoring
- Introduction to Windows Event Viewer.
- Understanding Security logs.
- Monitoring account-related activities.

### 4. Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4720 | A user account was created |
| 4624 | An account was successfully logged on |

## 🔍 Blue Team / SOC Analyst Perspective

Monitoring user account activities is an important part of security operations.

A SOC Analyst should:
- Monitor newly created user accounts.
- Review privileged group memberships.
- Investigate unexpected successful logon events.
- Correlate security events with other available evidence.
- Identify suspicious account activity and report findings.

## 💡 Key Learnings

- Windows provides different account types and permission levels.
- Administrative privileges should be restricted.
- Event Viewer helps analysts investigate security-related activities.
- Windows Security Event Logs provide valuable information for threat detection.
- Account monitoring helps identify potentially unauthorized activities.

## 🛠️ Tools & Technologies

- Windows
- Windows Event Viewer
- Windows Security Logs
- TryHackMe Lab Environment

## 📈 Skills Developed

- Windows User Account Management
- Security Log Analysis
- Basic Event Investigation
- Blue Team Fundamentals
- SOC Monitoring Concepts

## 📝 Personal Reflection

This session helped me understand how Windows user accounts, group permissions, and security logs contribute to system security.

I also learned why monitoring account creation and successful logon events is important for identifying potentially suspicious activities.

---

**Status:** Day 1 Documentation  
**Learning Journey:** TryHackMe Advent of Cyber 2026

*These are my own learning notes. No challenge flags, credentials, or proprietary room answers are included.*
