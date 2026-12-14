---
module: Password Attacks
category: cheatsheet
os: [linux]
tags:
  - cpts
  - password-attacks
  - linux
  - credential-hunting
  - cracking
  - mimipenguin
  - lazagne
---

# Linux Password Attacks Cheatsheet

Reference for extracting and cracking Linux credentials, hunting for secrets in files/configs/logs, and recovering credentials from memory and browsers.

**Related:** [[Password Cracking Cheatsheet|Password Cracking Cheatsheet]] · [[Network Services — Password Attacks Cheatsheet]] · [[Extracting Passwords From The Network]] · [[Windows — Password Attacks Cheatsheet]] · [[Password Attacks - Assessment Cheatsheet|Password Attacks - Assessment Cheatsheet]]

## Cracking Linux Credentials

With root access on a Linux host, you can extract local password hashes from `/etc/passwd` and `/etc/shadow` and crack them offline using John the Ripper (JtR) or hashcat. See [[Password Cracking Cheatsheet|Password Cracking Cheatsheet]] for hash identification, John/Hashcat mode selection, and rule/mask usage.
Use [unshadow](https://github.com/pmittaldev/john-the-ripper/blob/master/src/unshadow.c) (included with JtR) to merge `/etc/passwd` and `/etc/shadow` into a combined hash file:

```bash
sudo cp /etc/passwd /tmp/passwd.bak
sudo cp /etc/shadow /tmp/shadow.bak
unshadow /tmp/passwd.bak /tmp/shadow.bak > /tmp/unshadowed.hashes
```

Crack the combined hashes offline with `hashcat` (mode `1800` targets SHA-512 crypt `$6$`, common on Linux; verify your hash prefix first):

```bash
hashcat -m 1800 -a 0 /tmp/unshadowed.hashes rockyou.txt -o /tmp/unshadowed.cracked
```

> [!warning]
> **Cleanup:** Remove temporary files in `/tmp` (`/tmp/passwd.bak`, `/tmp/shadow.bak`, `/tmp/unshadowed.hashes`, `/tmp/unshadowed.cracked`) after finishing your session.

## Credential Hunting in Linux

### Searching for Configuration Files

Target common configuration extensions (`.conf`, `.config`, `.cnf`) while filtering out noisy system directories. Quote wildcard patterns in `find` so the shell does not expand them locally.

```bash
for ext in .conf .config .cnf; do
  echo -e "\nFile extension: $ext"
  find / -name "*$ext" 2>/dev/null | grep -Ev "/lib/|/fonts/|/share/|/core"
done
```

Search inside `.cnf` files for credential keywords (`user`, `password`, `pass`) while skipping commented lines:

```bash
for file in $(find / -name "*.cnf" 2>/dev/null | grep -Ev "/doc/|/lib/"); do
  echo -e "\nFile: $file"
  grep -Ei "user|password|pass" "$file" 2>/dev/null | grep -v "^[[:space:]]*#"
done
```

### Searching for Databases

Scan for local database and SQL dump extensions (`.sql`, `.db`, `.*db`, `.db*`) outside standard library, documentation, and header paths:

```bash
for ext in .sql .db ".*db" ".db*"; do
  echo -e "\nDB File extension: $ext"
  find / -name "*$ext" 2>/dev/null | grep -Ev "/doc/|/lib/|/headers/|/share/|/man/"
done
```

### Searching for Notes

Check user home directories for `.txt` files or extensionless files that may contain operational notes, endpoints, or credentials:

```bash
find /home/* -type f \( -name "*.txt" -o ! -name "*.*" \) 2>/dev/null
```

### Searching for Scripts

Automated scripts and compiled binaries frequently embed API keys, database strings, or service credentials. Search common script and source extensions (`.py`, `.pyc`, `.pl`, `.go`, `.jar`, `.c`, `.sh`):

```bash
for ext in .py .pyc .pl .go .jar .c .sh; do
  echo -e "\nFile extension: $ext"
  find / -name "*$ext" 2>/dev/null | grep -Ev "/doc/|/lib/|/headers/|/share/"
done
```

### Enumerating Cron Jobs

Scheduled tasks run commands or scripts automatically and sometimes contain hardcoded credentials or call writable scripts. Review both system-wide definitions (`/etc/crontab`, `/etc/cron.d/`, and `/etc/cron.*`) and per-user crontabs:

```bash
cat /etc/crontab
ls -la /etc/cron.*/ /etc/cron.d/ 2>/dev/null
```

### Enumerating History Files

Users sometimes type passwords or tokens directly on the command line. Inspect Bash history and startup files (`.bash_history`, `.bashrc`, `.bash_profile`) across user home directories:

```bash
tail -n 20 /home/*/.bash* 2>/dev/null
```

### Enumerating Log Files

Service and system logs can expose authentication events, `sudo` activity, failed logins, or misconfigurations where secrets were logged in plain text.

| **Log File** | **Typical Contents** |
| --- | --- |
| `/var/log/messages` | General system and service messages |
| `/var/log/syslog` | System activity and daemon logs (Debian/Ubuntu) |
| `/var/log/auth.log` | Authentication and authorization events (Debian/Ubuntu) |
| `/var/log/secure` | Authentication and security events (RHEL/CentOS) |
| `/var/log/boot.log` | System boot messages |
| `/var/log/dmesg` | Kernel ring buffer, hardware, and driver messages |
| `/var/log/kern.log` | Kernel warnings, errors, and logs |
| `/var/log/faillog` | Failed login attempt records |
| `/var/log/cron` | Cron daemon execution logs |
| `/var/log/mail.log` | Mail server activity logs |
| `/var/log/httpd` | Apache HTTP server logs (directory or log files) |
| `/var/log/mysqld.log` | MySQL server logs |

Inspect relevant log files manually to understand their format first, then filter for high-signal authentication and administrative keywords:

```bash
pattern="accepted|session opened|session closed|failure|failed|ssh|password changed|new user|delete user|sudo|COMMAND=|logs"
for logfile in /var/log/*; do
  [ -f "$logfile" ] || continue
  matches=$(grep -Ei "$pattern" "$logfile" 2>/dev/null)
  if [ -n "$matches" ]; then
    echo -e "\n#### Log file: $logfile"
    echo "$matches"
  fi
done
```

## Memory and Cache

### Mimipenguin

[Mimipenguin](https://github.com/huntergregal/mimipenguin) extracts cleartext credentials from active Linux processes and memory segments. It requires root privileges:

```bash
sudo python3 mimipenguin.py
```

### LaZagne

[LaZagne](https://github.com/AlessandroZ/LaZagne) retrieves stored credentials across multiple local sources, including OS keyrings (encrypted password stores protected by a master password or session unlock), applications, and browsers:

```bash
sudo python laZagne.py all
```

### Browser Credentials

Browsers store saved credentials locally in encrypted form. On Firefox, profile data lives under `~/.mozilla/firefox/` and saved logins are stored in `logins.json` (paired with `key4.db` / `cert9.db`). For Windows browser/DPAPI credential extraction, see [[Windows — Password Attacks Cheatsheet]].

```bash
ls -la ~/.mozilla/firefox/ | grep default
cat ~/.mozilla/firefox/*.default-release/logins.json 2>/dev/null | jq .
```

[Firefox Decrypt](https://github.com/unode/firefox_decrypt) extracts and decrypts credentials from Firefox profiles (modern versions use Python 3; older releases such as `0.7.0` support legacy environments):

```bash
python3 firefox_decrypt.py
```

## Verification & Cleanup

- **Verify hash extraction:** Confirm the unshadowed file contains expected users and hash formats before cracking (`grep -E '^[^:]+:\$' /tmp/unshadowed.hashes | head`).
- **Verify cracked credentials:** Re-check recovered passwords against the target service or local account where authorized (`su - <USER>`, SSH, or service login).
- **Cleanup:** Remove copied credential files, dumps, and cracking outputs from `/tmp` and any working directory:

```bash
rm -f /tmp/passwd.bak /tmp/shadow.bak /tmp/unshadowed.hashes /tmp/unshadowed.cracked
rm -f mimipenguin*.log lazagne*.log firefox_decrypt*.txt
history -c 2>/dev/null
```

## References

- [unshadow (John the Ripper)](https://github.com/pmittaldev/john-the-ripper/blob/master/src/unshadow.c)
- [Mimipenguin](https://github.com/huntergregal/mimipenguin)
- [LaZagne](https://github.com/AlessandroZ/LaZagne)
- [Firefox Decrypt](https://github.com/unode/firefox_decrypt)
