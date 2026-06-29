# 17 — Looting Checklist

[← Back to index](README.md)

Run this at **every shell, every privilege level**.

## Flags (do this first)
- [ ] `local.txt` / `proof.txt` located.
- [ ] **Screenshot the flag with `ip a` (Linux) or `ipconfig` (Windows) in the same frame — immediately, before any revert.** A proof hash with no matching IP shot can be rejected.

## Credentials — everywhere
- [ ] Config files, web app DB connection strings, `.env`
- [ ] `.bash_history`, PowerShell history (`ConsoleHost_history.txt`)
- [ ] `cmdkey /list`, saved RDP/browser creds
- [ ] KeePass `.kdbx`, password managers
- [ ] SSH keys (`~/.ssh/id_rsa`, `authorized_keys`)

## Hashes
- [ ] `/etc/shadow` (Linux)
- [ ] SAM/SYSTEM hives, `secretsdump` output (Windows)

## Pivot intel
- [ ] User lists → spraying / roasting
- [ ] Internal services (`netstat -tulpn` / `netstat -ano`) → pivot targets
- [ ] Network config, additional subnets, `/etc/hosts`

## The golden rule
> **Re-use every credential against every host and service before moving on.** One password is a key you try in every lock.

---

[← Prev: 16 — Antivirus Evasion](16-antivirus-evasion.md) | [Next: 18 — Exam Strategy →](18-exam-strategy.md)
