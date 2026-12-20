# 02 — Information Gathering & Scanning

[← Back to index](README.md)

## 2.1.1 nmap — The Core Scanner

```bash
# Phase 1 — fast all-ports (find every open port first)
sudo nmap -p- --min-rate 5000 -T4 TARGET -oA nmap/allports
PORTS=$(grep '/tcp.*open' nmap/allports.nmap | awk -F/ '{printf "%s,",$1}' | sed 's/,$//')

# Phase 2 — detailed service scan on open ports
sudo nmap -sV -sC -p$PORTS TARGET -oA nmap/detailed
# or
nmap -sCV -O -p- -oA full TARGET 

# Phase 3 — vulnerability scripts on interesting services
sudo nmap --script='vuln' -p$PORTS TARGET
sudo nmap --script='smb-vuln-*' -p 445 TARGET
sudo nmap --script='http-enum,http-title' -p 80,443 TARGET

# UDP scan (don't ignore UDP — often has interesting services)
sudo nmap -sU --top-ports 20 TARGET -oA nmap/udp
sudo nmap -sU --top-ports 100 -Pn -n TARGET --reason
sudo nmap -sU -p 161,500,1194,53,69 TARGET

# OS detection
sudo nmap -O TARGET

# Subnet sweep
sudo nmap -sn 10.11.x.0/24
sudo nmap -sn 10.11.x.0/24 --open
```

## 2.1.2 RustScan - The Flash

```bash
# scan open ports and send it to namp
rustscan -a TARGET -- -A 
rustscan -b 500 -a TARGET -- -sC -sV -Pn 
```


## 2.2 Passive Reconnaissance

```bash
# WHOIS
whois TARGET_DOMAIN

# DNS enumeration
dig TARGET_DOMAIN ANY
dig TARGET_DOMAIN mx
dig TARGET_DOMAIN ns
host TARGET_DOMAIN

# Zone transfer attempt
dig axfr TARGET_DOMAIN @NS_SERVER
host -l TARGET_DOMAIN NS_SERVER

# Subdomain enumeration
dnsrecon -d TARGET_DOMAIN -t std
dnsenum TARGET_DOMAIN
gobuster dns -d TARGET_DOMAIN -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Certificate transparency (passive subdomain discovery)
curl -s 'https://crt.sh/?q=%.TARGET_DOMAIN&output=json' | jq .[].name_value | sort -u

# Google dorking
#   site:TARGET_DOMAIN
#   site:TARGET_DOMAIN filetype:pdf
#   site:TARGET_DOMAIN inurl:admin
#   site:TARGET_DOMAIN intitle:'index of'
```

## 2.3 Web Scanning

```bash
# Nikto — web vulnerability scanner
nikto -h http://TARGET
nikto -h http://TARGET -output web/nikto.txt

# dirsearch 
dirsearch -u http://TARGET -x 404

# gobuster — directory and file fuzzing
gobuster dir -u http://TARGET \
    -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
    -x php,html,txt,bak,conf,js -t 50 -o web/gobuster.txt

# ffuf — faster fuzzing
ffuf -u http://TARGET/FUZZ \
    -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
    -e .php,.html,.txt,.bak -mc 200,301,302,401,403 -t 100

# Vhost discovery
ffuf -u http://TARGET -H 'Host: FUZZ.TARGET_DOMAIN' \
    -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
    -mc 200,301,302

# Vhost - IF some applications don't allow vhost fuzzing. Try This. 
ffuf -c -r -w "/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt" -u "http://FUZZ.TARGET/"

# Username Fuzzing - Run untill it completed. 
ffuf -request login.req -request-proto http -w /usr/share/seclists/Usernames/Names/names.txt

feroxbuster -u 'http://TARGET/' -w '/usr/share/seclists/Discovery/Web-Content/common.txt' -t 10 -L 10 -k -C 404 -x php

# whatweb — technology fingerprinting
whatweb -a 3 http://TARGET

# wpscan — WordPress specific
wpscan --url http://TARGET -e u,p,t,ap --api-token TOKEN
```

---

[← Prev: 01 — Methodology](01-methodology.md) | [Next: 03 — Service Enumeration →](03-service-enumeration.md)
