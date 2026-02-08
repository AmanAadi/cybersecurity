
# 💻 Command Line Cheatsheet

## File System & Processing
```bash
# Search recursively for text in files
grep -r "search_string" .

# Decode Base64
echo "encoded_string" | base64 -d

# Extract strings from binary/image
strings image.png

# Hide/Extract data in images
steghide extract -sf image.jpg
steghide embed -cf image.jpg -ef secret.txt

# File extraction
binwalk -e file.png   # Extract hidden files
7z e file.zip         # Unzip
```

## Networking & Recon
```bash
# NMAP: Aggressive scan
nmap -A -Pn 10.10.10.10

# GOBUSTER: Directory busting
gobuster dir -u http://target.com -w /path/to/wordlist.txt

# NIKTO: Web vulnerability scanner
nikto -h http://target.com

# SSH: Key login
ssh -i id_rsa user@ip
```

## Password Cracking
```bash 
# HYDRA: Brute force FTP
hydra -l user -P rockyou.txt ftp://10.10.10.10

# JOHN THE RIPPER: Crack zip password
zip2john file.zip > hash.txt
john hash.txt --wordlist=rockyou.txt

# HASHCAT: Crack hashes
hashcat -m 0 hash.txt rockyou.txt
```



