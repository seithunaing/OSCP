# OSCP — Complete Reference & Study Guide

> **Offensive Security Certified Professional (OSCP / PEN-200)**
> A complete, practical reference handbook for the OSCP exam and PWK labs.
> **Authorized use only — OffSec labs and authorized engagements.**

**Version 1.0 · 2026**

---

## ⚠️ Legal Notice

This material is for OSCP exam preparation and use in environments you own or are
explicitly authorized to test (PWK labs, authorized engagements). Running these techniques
against systems without written authorization is illegal. You are responsible for complying
with all applicable laws.

---

## Exam Overview

| | |
|---|---|
| **Provider** | Offensive Security (OffSec) |
| **Course** | PEN-200 (PWK — Penetration Testing with Kali Linux) |
| **Duration** | 23h 45m active + 24h report |
| **Format** | Fully practical — exploit real machines |
| **Pass score** | 70 / 100 |
| **Lab access** | 90-day PWK lab access included |
| **Metasploit** | Limited to one machine per exam |
| **Validity** | Lifetime — no renewal, OSCP+ - 3 Years |

**Scoring:** · 40 points AD + 3 local.txt flags (70 points) · 40 points AD + 2 local.txt flags + 1 proof.txt flag (70 points) · 20 points AD + 3 local.txt flags + 2 proof.txt flag (70 points) · 10 points AD + 3 fully completed stand-alone machines (70 points) · .

---

## Table of Contents

| # | Section |
|---|---------|
| 01 | [Penetration Testing Methodology](01-methodology.md) |
| 02 | [Information Gathering & Scanning](02-information-gathering-and-scanning.md) |
| 03 | [Service Enumeration — Port by Port](03-service-enumeration.md) |
| 04 | [Vulnerability Research & Exploit Development](04-vulnerability-research.md) |
| 05 | [Web Application Attacks](05-web-application-attacks.md) |
| 06 | [SQL Injection](06-sql-injection.md) |
| 07 | [Client-Side Attacks](07-client-side-attacks.md) |
| 08 | [File Transfers — Linux & Windows](08-file-transfers.md) |
| 09 | [Shells & Payloads](09-shells-and-payloads.md) |
| 10 | [Privilege Escalation — Linux](10-linux-privilege-escalation.md) |
| 11 | [Privilege Escalation — Windows](11-windows-privilege-escalation.md) |
| 12 | [Password Attacks & Credential Harvesting](12-password-attacks.md) |
| 13 | [Active Directory Attacks — OSCP Scope](13-active-directory-attacks.md) |
| 14 | [Pivoting & Port Redirection](14-pivoting-and-port-redirection.md) |
| 15 | [Metasploit Framework](15-metasploit-framework.md) |
| 16 | [Antivirus Evasion](16-antivirus-evasion.md) |
| 17 | [Looting Checklist](17-looting-checklist.md) |
| 18 | [Reporting & Documentation](18-reporting.md) |
| 19 | [Exam Strategy](19-exam-strategy.md) |
| 20 | [Master Cheatsheet](20-master-cheatsheet.md) |

> **Tip:** On GitHub, each rendered chapter has an auto-generated outline — click the
> list/outline icon at the top-right of the file view to jump between subsections.

---

## The OSCP Mindset — *Try Harder*

OSCP rewards methodology over memorized exploits. Enumerate everything before exploiting,
document every step, and when stuck: enumerate more, check different services, and look for
non-obvious vectors.

```
scan → enumerate every service → research vulns → exploit → stabilise shell
     → privesc enumeration → escalate → screenshot proof → repeat
```
