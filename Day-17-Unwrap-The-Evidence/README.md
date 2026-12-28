# 🎄 Day 17 – Unwrap the Evidence

![Domain](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team-blue)
![Topic](https://img.shields.io/badge/Topic-Digital%20Forensics-orange)
![Career](https://img.shields.io/badge/Career-SOC%20Analyst-purple)
![Day](https://img.shields.io/badge/Advent%20of%20Cyber-Day%2017-red)

## 📌 Room Information

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 17 |
| Room Name | Unwrap the Evidence |
| Topic | Digital Forensics |
| Focus Area | File Analysis and Evidence Recovery |
| Learning Track | SOC Analyst / Blue Team / DFIR |
| Environment | Linux Virtual Machine |

**Room Link:** [Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)

## 📖 Overview

This room introduces file-based forensic investigation through a simulated security incident.

The investigation involves recovering information from a damaged digital artifact by examining its binary structure, restoring its file header, inspecting metadata, and identifying concealed content.

The exercise demonstrates how forensic techniques can support security investigations and incident response.

## 🎯 Learning Objectives

- Understand digital forensics fundamentals.
- Identify files using their internal signatures.
- Examine hexadecimal file contents.
- Understand file header corruption.
- Restore damaged file signatures.
- Extract image metadata.
- Analyze timestamps and geographical metadata.
- Identify readable information within binary files.
- Detect and recover embedded archives.
- Understand evidence integrity and preservation.

## 📚 Topics Covered

### 1. Digital Forensics

Digital forensics involves collecting, preserving, examining, and interpreting digital evidence to support investigations.

Common areas include:

- Disk Forensics
- Memory Forensics
- Network Forensics
- File Forensics
- Mobile Forensics
- Cloud Forensics
- Malware Forensics

### 2. File Extensions and File Signatures

A file extension is a naming convention that indicates its expected format.

File signatures are recognizable byte patterns used to identify file formats based on their internal structure.

A misleading extension does not necessarily change the underlying file format.

### 3. Common File Signatures

| File Type | Hexadecimal Signature |
|---|---|
| JPEG | FF D8 FF |
| PNG | 89 50 4E 47 0D 0A 1A 0A |
| PDF | 25 50 44 46 |
| ZIP – Local File Header | 50 4B 03 04 |
| Windows PE / DOS Executable | 4D 5A |
| ELF Executable | 7F 45 4C 46 |
| GIF89a | 47 49 46 38 39 61 |

File signatures provide initial identification clues. Additional structural validation may be necessary.

### 4. Hexadecimal Analysis

Hexadecimal is a base-16 representation commonly used to inspect binary data.

Hexadecimal analysis enables investigators to examine:

- File headers
- Binary structures
- Damaged bytes
- Embedded signatures
- Readable text fragments
- Unexpected file contents

### 5. File Header Recovery

A damaged file header may prevent applications from recognizing a file even when much of its content remains intact.

Forensic recovery involves identifying the expected format, examining the damaged structure, and restoring the necessary bytes on a working copy.

Original evidence should remain unchanged.

### 6. Metadata Analysis

Metadata describes properties associated with digital files.

Potential metadata fields include:

- Creation timestamps
- Modification timestamps
- Camera information
- Software information
- Image dimensions
- GPS coordinates
- Document authorship

Metadata may be missing, inaccurate, or intentionally modified. Findings should be independently corroborated.

### 7. EXIF Metadata

EXIF stands for Exchangeable Image File Format.

It is commonly associated with digital photographs and may contain information about the device, capture time, camera settings, and location.

### 8. Embedded File Analysis

Digital artifacts may contain additional data or embedded files.

Signature scanning and binary inspection can help identify:

- Embedded archives
- Appended content
- Readable text
- Unexpected binary structures
- Concealed information

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| file | Identify file formats |
| xxd | Inspect hexadecimal data |
| hexedit | Examine and modify bytes on working copies |
| ExifTool | Inspect file metadata |
| strings | Extract readable character sequences |
| Binwalk | Identify embedded file signatures |
| unzip | Inspect and extract ZIP archives |
| sha256sum | Calculate SHA-256 hashes |
| stat | Examine filesystem metadata |

Hashing and filesystem metadata inspection are supplementary forensic best practices.

## 🧪 Practical Investigation

### Phase 1 – Evidence Preservation

Before modifying an artifact, calculate its hash and create a working copy.

```bash
sha256sum evidence.bin
cp -p evidence.bin evidence-working.bin
sha256sum evidence-working.bin
```

The original evidence and working copy should initially produce identical hashes.

### Phase 2 – File Identification

```bash
file evidence-working.bin
xxd -l 64 evidence-working.bin
```

Objectives:

- Identify the apparent file format.
- Examine the beginning of the file.
- Recognize potential header corruption.
- Determine the appropriate recovery approach.

### Phase 3 – File Header Recovery

```bash
hexedit evidence-working.bin
file evidence-working.bin
```

The working copy can be repaired after identifying the correct file format and required header bytes.

The repaired artifact should be validated before further analysis.

### Phase 4 – Metadata Examination

```bash
exiftool evidence-working.bin
```

Inspect selected metadata fields:

```bash
exiftool -DateTimeOriginal -GPSPosition evidence-working.bin
```

Objectives:

- Examine available timestamps.
- Identify device-related metadata.
- Review geographical information when present.
- Identify potential investigation leads.

### Phase 5 – Readable Text Analysis

```bash
strings -n 6 evidence-working.bin
```

This helps identify readable character sequences that may provide useful forensic context.

### Phase 6 – Embedded File Detection

```bash
binwalk evidence-working.bin
```

Review detected signatures and offsets to identify potential embedded content.

### Phase 7 – Archive Inspection

```bash
unzip -l evidence-working.bin
```

When an embedded ZIP archive is confirmed, its contents can be examined and recovered within an isolated, authorized forensic environment.

### Phase 8 – Evidence Documentation

```bash
sha256sum evidence-working.bin
stat evidence-working.bin
```

Document the original artifact, modifications, recovered information, and relevant investigation observations.

The filenames above are generic examples. Actual lab filenames and verified results should be recorded separately.

## 🔍 SOC Analyst Perspective

Digital forensics supports security investigations by enabling analysts to examine suspicious artifacts and establish evidence-based conclusions.

Common SOC use cases include:

- Suspicious email attachment investigation.
- Malware artifact triage.
- File type mismatch detection.
- Unauthorized data transfer investigation.
- Concealed content identification.
- Evidence recovery.
- Security incident reconstruction.
- Threat intelligence enrichment.

## 🚨 Potential Indicators of Suspicious Activity

| Indicator | Potential Security Concern |
|---|---|
| File extension mismatch | Possible file masquerading |
| Unexpected header corruption | Possible tampering or accidental damage |
| Unknown embedded archive | Potential concealed content |
| Suspicious readable strings | Possible malicious artifact |
| Unexpected metadata | Potential investigation lead |
| Unfamiliar network indicators | Possible suspicious communication |
| Unexpected file hash change | Potential evidence modification |

These observations require validation and are not independently sufficient to confirm malicious activity.

## 📋 Digital Forensic Investigation Methodology

1. Identify the relevant digital artifact.
2. Preserve the original evidence.
3. Calculate cryptographic hashes.
4. Create a working copy.
5. Identify the file format.
6. Examine the binary structure.
7. Recover damaged content when appropriate.
8. Extract relevant metadata.
9. Examine embedded information.
10. Correlate findings with other evidence.
11. Document the investigation.
12. Escalate confirmed security concerns.

## 🔐 Evidence Integrity and Chain of Custody

Evidence integrity ensures that digital evidence remains protected from unauthorized modification.

A chain of custody documents the collection, possession, transfer, examination, and storage of evidence.

Important documentation includes:

- Evidence identifier
- Collection timestamp
- Original filename
- Collection source
- Cryptographic hash
- Responsible investigator
- Examination activities
- Evidence transfer records

## 🎯 MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1027 | Obfuscated Files or Information |
| T1027.003 | Steganography |
| T1027.009 | Embedded Payloads |
| T1036 | Masquerading |
| T1560 | Archive Collected Data |
| T1070 | Indicator Removal |

These techniques are supplementary references for potentially related adversarial behaviors. Their applicability depends on verified evidence and attacker intent.

## 🛡️ Defensive Security Recommendations

- Preserve suspicious artifacts before analysis.
- Verify file types rather than trusting extensions.
- Inspect suspicious attachments in isolated environments.
- Monitor unexpected archive creation and transfer.
- Deploy endpoint detection and response solutions.
- Implement email attachment security controls.
- Use cryptographic hashes for evidence integrity.
- Maintain appropriate forensic documentation.
- Correlate recovered indicators with SIEM and EDR telemetry.

## 📈 Skills Targeted

- Digital Forensics Fundamentals
- File Signature Analysis
- Hexadecimal Inspection
- File Header Recovery
- Metadata Analysis
- EXIF Examination
- Embedded File Detection
- Evidence Preservation
- Cryptographic Hashing
- Incident Investigation
- DFIR Fundamentals

## 📋 Actual Lab Findings

| Investigation Field | Observation |
|---|---|
| Evidence identification | To be recorded |
| Initial file condition | To be recorded |
| Header recovery | To be recorded |
| Metadata examination | To be recorded |
| Embedded content analysis | To be recorded |
| Evidence integrity verification | To be recorded |
| Investigation conclusion | To be recorded |

This section should be updated using verified and sanitized lab observations.

## 📸 Lab Screenshots

Sanitized screenshots of the forensic investigation can be added to the Screenshots directory.

Challenge answers, passwords, flags, sensitive coordinates, and restricted evidence contents are excluded.

## 💡 Key Takeaways

- File extensions alone are insufficient for reliable identification.
- Binary signatures provide valuable forensic clues.
- Damaged files may contain recoverable information.
- Metadata can support incident investigations.
- Digital artifacts may contain concealed content.
- Original evidence must be preserved.
- Cryptographic hashes support evidence integrity verification.
- Forensic conclusions require evidence validation and correlation.

## 📝 Personal Reflection

This learning session demonstrates the importance of examining digital artifacts beyond their visible appearance.

File signature analysis, metadata examination, and evidence recovery provide valuable foundations for security investigations.

These concepts are relevant to my learning journey toward becoming a SOC Analyst and developing Digital Forensics and Incident Response skills.

## 📚 References

- [TryHackMe – Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)
- [ExifTool Documentation](https://exiftool.org/)
- [Binwalk](https://github.com/ReFirmLabs/binwalk)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [NIST SP 800-86 – Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)

---
<img width="1917" height="918" alt="image" src="https://github.com/user-attachments/assets/d7095aad-137d-4e59-8fb0-c03e68bceac0" />

<img width="1917" height="917" alt="image" src="https://github.com/user-attachments/assets/2bd7e776-df1c-49ef-8793-7c30803030ea" />

**Learning Journey:** TryHackMe Advent of Cyber 2026

**Career Focus:** SOC Analyst | Blue Team | DFIR

**Status:** Day 17 Learning Documentation

> This documentation is intended for educational and defensive cybersecurity purposes. No challenge flags, passwords, or restricted challenge answers are included.
