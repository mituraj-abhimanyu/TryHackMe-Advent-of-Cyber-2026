# Day 04 — /home Alone

**Event:** TryHackMe Advent of Cyber 2026  
**Room:** [/home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)  
**Topic:** Linux Command-Line Interface (CLI)  
**Category:** Linux Fundamentals  
**Status:** Completed *(mark as completed only after finishing the room)*

---

## 1. Overview

Day 4 of Advent of Cyber 2026 introduces the fundamentals of the Linux Command-Line Interface (CLI).

In this challenge, McSkidy discovers an old machine in the Wareville Data Centre. By using basic Linux commands, we investigate the machine, identify the logged-in user, check its hostname and uptime, explore the filesystem, and read an old note.

This room demonstrates how command-line skills help cybersecurity professionals understand and investigate Linux systems.

## 2. Learning Objectives

- Navigate the Linux filesystem using terminal commands.
- Identify the current working directory.
- List visible and hidden files.
- Identify the current logged-in user.
- Retrieve the system hostname.
- Check how long a system has been running.
- Read text files directly from the terminal.
- Understand how basic Linux enumeration supports security investigations.

## 3. Linux CLI Fundamentals

The **Command-Line Interface (CLI)** allows users to interact with an operating system by entering text-based commands.

Linux administrators, system engineers, penetration testers, and SOC analysts use the CLI to manage systems, investigate activity, troubleshoot issues, and automate tasks.

### Commands Practised

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -l` | Displays files in long format, including permissions and metadata. |
| `ls -a` | Displays hidden files and directories. |
| `whoami` | Displays the current logged-in username. |
| `hostname` | Displays the system's hostname. |
| `uptime` | Shows how long the system has been running. |
| `uptime -p` | Displays uptime in a human-readable format. |
| `cat` | Displays the contents of a file. |

## 4. Practical Investigation

### Step 1 — Identify the Current Directory

**Command:**

```bash
pwd
```

**Purpose:** Displays the absolute path of the current working directory.

**Security relevance:** Helps an analyst establish their location before inspecting files or executing commands.

### Step 2 — List Files and Directories

**Commands:**

```bash
ls
ls -l
ls -a
```

**Purpose:**
- `ls` lists directory contents.
- `ls -l` provides detailed file information.
- `ls -a` includes hidden files and directories.

**Security relevance:** Hidden files and unusual directory contents may provide useful leads during an investigation. Their presence alone does not prove malicious activity.

### Step 3 — Identify the Current User

**Command:**

```bash
whoami
```

**Purpose:** Identifies the username associated with the current session.

**Security relevance:** Knowing which account is active is important when investigating permissions, suspicious sessions, and possible account misuse.

### Step 4 — Identify the Hostname

**Command:**

```bash
hostname
```

**Purpose:** Displays the name assigned to the Linux machine.

**Security relevance:** Hostnames help analysts identify systems and correlate evidence across an organisation's infrastructure.

### Step 5 — Check System Uptime

**Commands:**

```bash
uptime
uptime -p
```

**Purpose:** Displays how long the system has been running, along with additional system activity information.

**Security relevance:** Uptime can provide useful context during an investigation. It should be correlated with system logs, reboot records, and other evidence rather than treated as proof of compromise.

### Step 6 — Read a Text File

**Command:**

```bash
cat notes.txt
```

**Purpose:** Prints the contents of a text file in the terminal.

**Security relevance:** Analysts frequently inspect configuration files, notes, scripts, and other text-based artefacts while investigating Linux systems.

## 5. Key Linux Concepts

### Working Directory

The directory in which a user is currently operating. The `pwd` command displays its absolute path.

### Hidden Files

On Linux, filenames beginning with a dot (`.`) are generally treated as hidden files. The `ls -a` command displays them.

### Hostname

A hostname is the name assigned to a device on a network. It helps distinguish one machine from another.

### System Uptime

Uptime represents the time elapsed since the system was last started.

### File Permissions

Linux file permissions control who can read, write, or execute files. The long listing format from `ls -l` helps inspect permission information.

## 6. SOC Analyst Perspective

Linux CLI knowledge is useful for Blue Team and SOC operations because analysts often need to investigate Linux servers and endpoints.

Common investigation activities include:

- Identifying the user associated with a session.
- Confirming which host is under investigation.
- Reviewing directories and hidden files.
- Inspecting suspicious scripts and text files.
- Checking system uptime and correlating it with logs.
- Gathering initial information before deeper analysis.

These commands provide basic host-enumeration context. They should be combined with authentication logs, process information, network connections, file metadata, and endpoint telemetry for a complete investigation.

## 7. Important Takeaways

- The Linux CLI provides direct interaction with the operating system.
- `pwd` identifies the current directory.
- `ls -l` and `ls -a` provide additional filesystem visibility.
- `whoami` identifies the active user.
- `hostname` identifies the machine.
- `uptime -p` provides readable uptime information.
- `cat` helps inspect text files.
- Basic Linux enumeration is an important foundation for system administration and cybersecurity investigations.

## 8. Screenshots / Practical Evidence

<img width="1891" height="906" alt="Screenshot 2026-12-16 000132" src="https://github.com/user-attachments/assets/028d63cc-cc77-4892-96f9-7925691637ed" />


<img width="1912" height="915" alt="image" src="https://github.com/user-attachments/assets/93e47449-2899-4f4a-b8aa-3ccc58560d1f" />


Recommended evidence:

1. Day 4 room overview and learning objectives.
2. Terminal showing the `pwd` command.
3. Directory listing using `ls -l` or `ls -a`.
4. Current user identification using `whoami`.
5. Hostname identification using `hostname`.
6. System uptime using `uptime -p`.
7. File inspection using `cat`.

*Ensure screenshots do not expose passwords, credentials, personal information, or challenge flags.*

## 9. Skills Practised

- Linux Command-Line Interface
- Linux Filesystem Navigation
- Basic Linux Enumeration
- User and Host Identification
- System Information Gathering
- File Inspection
- Cybersecurity Investigation Fundamentals

## 10. Personal Learning Reflection

Day 4 helped me become more comfortable with the Linux terminal and understand how basic commands can reveal useful information about a system.

I learned that identifying the current user, hostname, working directory, system uptime, and file contents is an important first step when examining an unfamiliar Linux machine.

These fundamentals will support my continued learning in Linux administration, Blue Team operations, and SOC analysis.

---

**Learning Journey:** TryHackMe Advent of Cyber 2026  
**Repository:** [TryHackMe-Advent-of-Cyber-2026](https://github.com/)  

*This repository contains personal learning notes and practical observations. It is not an official TryHackMe walkthrough.*
