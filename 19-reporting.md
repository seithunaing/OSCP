# 19 — Reporting — OSCP Exam Report

[← Back to index](README.md)

## The Report is as Important as the Exploit

OSCP requires a professional penetration test report submitted within 24 hours of the exam
ending. A machine with a valid `proof.txt` screenshot but no documentation can score **ZERO**.
OffSec provides a report template. Your report must include: service version enumeration,
vulnerability description, step-by-step exploitation with commands and screenshots, and
`local.txt`/`proof.txt` screenshots with `whoami` + `hostname` + IP.

## 19.1 Required Screenshots for Each Machine

| Screenshot | Command to Run | Notes |
|------------|----------------|-------|
| Initial access proof | `whoami && hostname && ipconfig`/`ifconfig` | Note and screenshot |
| Local flag | `cat /home/*/local.txt` or `cat C:\Users\*\Desktop\local.txt` | Include flag value |
| Root/System flag | `cat /root/proof.txt` or `cat C:\Users\Administrator\Desktop\proof.txt` | Include flag value |
| Root proof screenshot | `whoami` (root/SYSTEM) + hostname + IP + `cat proof.txt` | Combined screenshot |

## 19.2 Required Proof Screenshot Format

```bash
# Linux proof screenshot — capture ALL in one terminal
whoami && hostname && cat /root/proof.txt && ip addr show
```

```cmd
:: Windows proof screenshot
whoami && hostname && type C:\Users\Administrator\Desktop\proof.txt && ipconfig
```

> Take the screenshot immediately — don't rely on notes alone. If Metasploit is used,
> document which machine and why it was chosen.

## 19.3 Report Structure

| Section | Content | Notes |
|---------|---------|-------|
| Executive Summary | High-level overview for non-technical audience | Brief, no commands |
| Methodology | Approach, phases, tools overview | Standard pentest process |
| Attack Narrative | Chronological story of the attack chain | Step-by-step per machine |
| Per-Machine Findings | Each machine: recon → vuln → exploit → privesc → flag | Include all screenshots |
| Appendix | Tool versions, additional evidence, raw output | Support documentation |

---

[← Prev: 18 — Exam Strategy](18-exam-strategy.md) | [Next: 20 — Master Cheatsheet →](19-master-cheatsheet.md)
