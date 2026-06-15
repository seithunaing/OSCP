# 19 — Exam Strategy — How to Pass OSCP

[← Back to index](README.md)

## 19.1 Before the Exam

| Preparation Item | Details |
|------------------|---------|
| Lab machines | Complete all PWK lab machines — especially AD sets and BOF practice |
| TJ Null's list | Practice HackTheBox and VulnHub machines from TJ Null's OSCP prep list |
| Note templates | Set up your note-taking structure — CherryTree or Obsidian with templates |
| Report template | Download and customize OffSec's report template before the exam |
| VPN test | Test the exam VPN connection and tools a day before |
| Tool check | Verify all tools work: nmap, gobuster, linpeas, winpeas, searchsploit |
| Wordlists ready | Ensure rockyou.txt and seclists are readily accessible |
| Screenshot tool | Know how to take and save screenshots quickly |

## 19.2 Exam Day Time Management

| Time Window | Recommended Action | Points Goal |
|-------------|--------------------|-------------|
| Hours 1–2 | Scan ALL machines simultaneously — build full picture before attacking | 0 pts — mapping |
| Hours 2–6 | Attack easy/medium standalones — aim for initial access on 1–2 machines | 10–20 pts |
| Hours 6–14 | Focus on AD set — worth 40 pts — prioritize if possible | 40 pts target |
| Hours 14–18 | Root remaining standalone machines | Full 30 pts from standalones |
| Hours 18–22 | Mop up — revisit stuck machines with fresh perspective | Buffer time |
| Hour 22–23 | Verify all screenshots, collect all flags, check proof.txt values | Quality check |
| Hour 23–23:45 | Graceful shutdown — take final screenshots, confirm documented | Final prep |

## 19.3 If You Get Stuck

| Stuck Situation | Action |
|-----------------|--------|
| No entry point after scanning | Enumerate more: UDP scan, full port scan, check ALL ports, vhost fuzzing |
| Web app with no obvious vuln | Check source code, JavaScript files, API endpoints, hidden parameters |
| Have shell but no privesc path | Run linpeas/winpeas again; check pspy; look for unusual SUID/services |
| Exploit not working | Check architecture (x86 vs x64), adjust offset/bad chars, try different payload |
| AD machine stuck | Enumerate more users/shares; try password spraying; check GPP passwords |
| Nothing working after 2 hours | Leave and come back — fresh eyes on a different machine first |
| Low on time | Abandon hard machines, ensure easy/medium machines are fully rooted + screenshots |

## 19.4 Scoring Optimization

You need **70 points** to pass. 3 full machines (30 pts) + AD set (40 pts) = 70 pts exactly.
If you complete AD and 2 full machines, you pass even without bonus points. With bonus points
(10), you can pass with 2 machines + partial AD. **Target the AD set early — it's
all-or-nothing.**

---

[← Prev: 18 — Reporting](18-reporting.md) | [Next: 20 — Master Cheatsheet →](20-master-cheatsheet.md)
