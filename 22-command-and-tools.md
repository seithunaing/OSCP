# 22 - Command and Tools (WIP)

[← Back to index](README.md)

## Useful Command & Tools 

```bash
# EXE file enumeration 
file file.exe
readpe file.exe
pesec file.exe
strings file.exe
strings -a files.exe | grep -iE -A5 -B5 'User'
```

### SSH Key

```bash
ssh-keygen -t ed25519 -f ./id_ed25519

# Add key to Target' .ssh/authorized_keys file. 
echo 'id_ed25519.pub' > authorized_keys 
```


---

[← Back to index](README.md)d