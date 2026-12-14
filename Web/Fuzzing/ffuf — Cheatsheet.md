---
module: Web
category: cheatsheet
os: [linux]
tags:
  - cpts
  - web
  - fuzzing
  - ffuf
  - enumeration
---

# ffuf Cheatsheet

**ffuf** (Fuzz Faster U Fool) is a fast command-line web fuzzer written in Go. You provide a request template containing a placeholder, supply candidate values from a wordlist or command, and ffuf sends many modified HTTP requests to identify responses that differ in useful ways.

## Basic Pattern

```text
Request template + placeholder + input values = many test requests
```

## Directory Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ
```

## Extension Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://SERVER_IP:PORT/blog/indexFUZZ
```

## Page Fuzzing

```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-big.txt:FUZZ -u http://SERVER_IP:PORT/blog/FUZZ.php
```

## Recursive Fuzzing

```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-big.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ -recursion -recursion-depth 1 -e .php -v
```

## Subdomain Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.inlanefreight.com/
```

## VHost Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H 'Host: FUZZ.academy.htb'
```

## GET Parameter Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://admin.academy.htb:PORT/admin/admin.php?FUZZ=key -fs xxx
```

## POST Parameter Fuzzing

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://admin.academy.htb:PORT/admin/admin.php -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs xxx
```

## Value Fuzzing

```bash
ffuf -w ids.txt:FUZZ -u http://admin.academy.htb:PORT/admin/admin.php -X POST -d 'id=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs xxx
```

## Verification

- Manually confirm interesting hits in a browser or with `curl` to rule out false positives.
- Compare status code, response size, words, and lines; adjust filters (`-fs`, `-fc`, `-fw`, `-fl`) as needed.
- For parameter/value fuzzing, validate the behavior change (different content, auth bypass, error, or included file) before reporting.

## Cleanup

- Stop long-running ffuf scans with `Ctrl+C` when finished.
- Remove saved output files from your attack host if they contain sensitive lab data.

## See Also

- [[CPTS Cheatsheet - File Inclusion (LFI & RFI)]] — Use fuzzing to discover LFI parameters, paths, and files.
