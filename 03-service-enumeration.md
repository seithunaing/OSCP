# 03 — Service Enumeration: Port by Port

[← Back to index](README.md)

## 3.1 SMB / Samba (445, 139)

```bash
# Null session enumeration
smbclient -L //TARGET -N
crackmapexec smb TARGET
crackmapexec smb TARGET --shares -u '' -p ''
enum4linux-ng -A TARGET

# RID cycling — enumerate users
impacket-lookupsid anonymous@TARGET -no-pass
crackmapexec smb TARGET -u '' -p '' --rid-brute

# Access shares
smbclient //TARGET/SHARENAME -N
smbclient -U 'DOMAIN/$USER%$PASS' //$DC_IP/SHARED-NAME

smbmap -H TARGET
smbmap -H TARGET -u USER -p PASS -r SHARE

# SMB vulnerabilities
sudo nmap --script='smb-vuln-ms17-010,smb-vuln-ms08-067' -p 445 TARGET

# Mount SMB share
sudo mount -t cifs //TARGET/SHARE /mnt -o username=user,password=pass
```

## 3.2 FTP (21)

```bash
# Anonymous FTP
ftp TARGET
# Username: anonymous   Password: anonymous or blank

# Type passvie if in Extended Passvie Mode.
passive 

# nmap FTP scripts
nmap --script='ftp-anon,ftp-bounce,ftp-syst,ftp-brute' -p 21 TARGET

# Download all files recursively
wget -m --no-passive ftp://anonymous:@TARGET

# Brute force FTP
hydra -l admin -P /usr/share/wordlists/rockyou.txt ftp://TARGET
```

## 3.3 HTTP / HTTPS (80, 443, 8080, 8443)

```bash
# Manual checks
curl -I http://TARGET
curl -s http://TARGET/robots.txt
curl -s http://TARGET/sitemap.xml
curl -s http://TARGET/.well-known/
curl -s http://TARGET/server-status

# Check common sensitive files
for path in 'wp-login.php' 'admin' 'administrator' 'login' '.git/config' \
    'backup.zip' 'db.php' 'config.php' 'web.config' '.env'; do
    curl -so /dev/null -w '%{http_code} %{url}\n' http://TARGET/$path
done

# View page source and JS files
curl -s http://TARGET/ | grep -i 'src\|href\|action\|api'
```

## 3.4 RPC - NFS (111, 2049)

- [nfsclient](https://github.com/mubix/nfsclient) 

```bash
# Port 2049 open 
showmount TARGET
apt-cache search showmount
showmount -e TARGET 

mkdir mnt
sudo mount -t nfs TARGET:/mnt/<name> mnt
# download the file
cp file ..

# Check the version, SUID, and remount with root user if needed.
sudo su     # touch text 
umount mnt 
mount -t nfs -o vers=3,rw TARGET:/mnt/<name> mnt

# Use nfsclient 
sudo ./nfsclient TARGET:/mnt/<name> root:0:0: ls /
# Check version and permission
```


## 3.5 SNMP (UDP 161)

```bash
# namp detail
nmap -sU -p 161 --script snmp-info TARGET 

snmpwalk -v3 -l noAuthNoPriv -u USER TARGET 
legba snmp3 --target TARGET -U users.txt -P passwords.txt
snmpwalk -v3 -u USER -A passwphrase TARGET -l authNoPriv
[or]
snmpbulkwalk -v3 -l authNoPriv -u USER -A TARGET

# Brute force community strings
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt TARGET

# Comment out mibs; at "/etc/snmp/snmp.conf"
snmpbulkwalk -v2c -c $community-string TARGET nsExtendOutput1

# Walk SNMP tree 
snmpwalk -v2c -c STRING TARGET
snmpwalk -v1 -c STRING TARGET 1.3.6.1.4.1.77.1.2.25       # Windows users
snmpwalk -v1 -c STRING TARGET 1.3.6.1.2.1.25.4.2.1.2      # Running processes
snmpwalk -v1 -c STRING TARGET 1.3.6.1.2.1.25.6.3.1.2      # Installed software

# snmp-check
snmp-check TARGET -c STRING
```

## 3.6 Git (.git) 

```bash
mkdir src

git-dumper http://TARGET/.git src/
git log 
git show xxxx
grep -R TARGET 
```

## 3.7 Docker 

```bash
# If we found docker-config
mkdir name 
cd name 
vi docker-config.yaml
docker compose up -d
docker compose ps 
```

## 3.8 MySQL 

```sql
sqlite3 name.db .dump
sqlite3 name.db
.schema 
```

## 3.9 KeePassXC

```bash
keepassxc-cli ls recovery.kdbx 

# If password protected 
python3 keepass2john.py recovery.kdbx 

# or
Use KeePassXC GUI app
```

## 4.0 Gitea 

```bash
# Check Vhost & Explore tab. | .env | docker-compose.yml 
mkdir gitea 
cd gitea
docker compose up -d 
docker compose ps 
# Check the service
docker compose exec -it gitea bash
```

## 4.1 Redis

```bash
redis-cli -h $IP
> auth $PASS
> keys * 
> get "pk:.."
```

## 4.2 Rsync 

```bash
nmap -sV --script "rsync-list-modules" -p $PORT $RHOST

# Sync files from Target Machine 
rsync -avz RHOST::$NAME . 

# Sync files from Kali Machine 
# Example adding pub key + authourized_keys and rsync .ssh folder
rsync -av /path/to/file/.ssh rsync://$NAME@RHOST/$NAME/.ssh 
```

## 4.2 Other Services

| Port | Service | Key Enumeration Commands |
|------|---------|--------------------------|
| 22 | SSH | `ssh-audit TARGET`; banner grab `nc TARGET 22`; try defaults; check version CVEs |
| 25 | SMTP | `telnet TARGET 25`; `EHLO`; `VRFY user`; `smtp-user-enum -M VRFY -U users.txt -t TARGET` |
| 79 | Finger | `finger @TARGET`; `finger admin@TARGET` | 
| 110 | POP3 | `telnet TARGET 110`; `USER`/`PASS`; `LIST`; `RETR 1` |
| 135 | Rpc |  | 
| 143 | IMAP | `telnet TARGET 143`; `LOGIN user pass`; `SELECT INBOX`; `FETCH 1 BODY[]` |
| 1433 | MSSQL | `impacket-mssqlclient sa@TARGET`; `crackmapexec mssql TARGET -u sa -p ''` |
| 3128 | Squid | `curl -i --proxy http://$IP:3128 http://$IP` |
| 3306 | MySQL | `mysql -h TARGET -u root -p`; `mysqldump`; `show databases` |
| 3389 | RDP | `nmap --script='rdp-enum-encryption'`; `xfreerdp /v:TARGET /u:user /p:pass` |
| 5985 | WinRM | `evil-winrm -i TARGET -u user -p pass`; `crackmapexec winrm TARGET` |
| 5432 | PgSQL | `psql -h TARGET -U postgres -p 5437`; `\l`; `SELECT version()` |
| 8978 | CloudBeaver |  |

- [IMAP Sessions](https://www.atmail.com/blog/imap-101-manual-imap-sessions/)

## Windows EXE & Dotnet - monodis 

```bash
monodis Name.exe > Name.il

grep -Ei "ldap|password|DirectoryEntry|DirectorySearcher|Decrypt|AES|key" UserInfo.il
```


---

[← Prev: 02 — Information Gathering & Scanning](02-information-gathering-and-scanning.md) | [Next: 04 — Vulnerability Research →](04-vulnerability-research.md)
