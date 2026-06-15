# 01 — Penetration Testing Methodology

[← Back to index](README.md)

## Try Harder — The OSCP Mindset

OSCP is not about memorizing exploits. It tests your ability to think systematically,
enumerate thoroughly, and persist when things are unclear. The exam rewards methodology over
knowledge of specific tools. Enumerate everything before exploiting. Document every step.
When stuck: enumerate more, check different services, look for non-obvious attack vectors.

## 1.1 The Penetration Testing Process

| Phase | Activities | Key Outputs |
|-------|-----------|-------------|
| 1. Planning | Define scope, rules of engagement, objectives | Scope document, rules of engagement |
| 2. Reconnaissance | Passive OSINT, DNS, WHOIS, certificates, job postings | Target list, technology stack, employee names |
| 3. Scanning | Port scan, service detection, OS fingerprinting | Open ports, service versions, OS |
| 4. Enumeration | Service-specific deep enumeration per port | Usernames, shares, versions, vulnerabilities |
| 5. Exploitation | Exploit identified vulnerabilities to gain access | Initial shell, foothold |
| 6. Post-Exploitation | Privilege escalation, credential harvesting, persistence | Root/SYSTEM access, credentials, flags |
| 7. Pivoting | Use compromised host to reach internal networks | New network access, additional targets |
| 8. Reporting | Document findings, evidence, remediation guidance | Professional penetration test report |

## 1.2 OSCP Attack Workflow — Machine Checklist

```bash
# For every machine in the exam:

# 1. Scan
sudo nmap -p- --min-rate 5000 -T4 TARGET -oA nmap/allports
sudo nmap -sV -sC -O -p PORTS TARGET -oA nmap/detailed

# 2. Enumerate every service
#    Web:    gobuster, nikto, manual browsing, source code review
#    SMB:    enum4linux, crackmapexec, smbclient
#    FTP:    anonymous login, directory listing
#    SSH:    version, banner grab
#    SMTP:   user enumeration
#    Others: service-specific tools

# 3. Research vulnerabilities
searchsploit SERVICE VERSION
# Google: 'SERVICE VERSION exploit site:exploit-db.com'

# 4. Exploit -> initial access
#    Try public exploits, modify if needed

# 5. Post-exploitation
#    Find flags:
find / -name local.txt -o -name proof.txt 2>/dev/null
#    Enumerate for privesc: LinPEAS, WinPEAS, manual checks

# 6. Root/SYSTEM -> second flag

# 7. Take proof screenshots
whoami && hostname && ifconfig    # or ipconfig on Windows
cat proof.txt
```

## 1.3 Note-Taking Discipline

The OSCP exam requires a professional penetration test report submitted within 24 hours of
the exam ending. Document every step: commands run, output received, screenshots of flags
with `whoami`/`hostname`/`ifconfig`, vulnerabilities found, exploitation steps. Use a
structured note-taking tool (Obsidian, CherryTree, or KeepNote). Create a folder per machine.

```text
# Machine notes template
# Machine:    TargetName
# IP:         10.11.x.x
# OS:         Linux / Windows
# Difficulty: Easy / Medium / Hard

# OPEN PORTS
#   22  - SSH  - OpenSSH 7.9
#   80  - HTTP - Apache 2.4.38
#   445 - SMB

# VULNERABILITIES FOUND
#   CVE-XXXX-XXXX - Service/Component - Description

# EXPLOITATION STEPS
#   1. Found X via enumeration
#   2. Modified exploit Y to change LHOST
#   3. Executed: python3 exploit.py TARGET 80

# INITIAL SHELL
#   User: www-data

# PRIVESC PATH
#   Found SUID binary /usr/bin/X
#   GTFOBins: sudo X -> shell

# FLAGS
#   local.txt: [flag content]
#   proof.txt: [flag content]
```

---

[← Back to index](README.md) | [Next: 02 — Information Gathering & Scanning →](02-information-gathering-and-scanning.md)
