---
module: Information Gathering
category: tool
os: [linux]
tags:
  - cpts
  - nmap
  - nse
  - scanning
  - enumeration
---

# Nmap Scripting Engine (NSE)

The Nmap Scripting Engine (NSE) is another handy feature of Nmap. It provides us with the possibility to create scripts in Lua for interaction with certain services. There are a total of 14 categories into which these scripts can be divided:

## Script Categories

| Category | Description |
| :--- | :--- |
| **auth** | Determination of authentication credentials. |
| **broadcast** | Scripts used for host discovery by broadcasting; discovered hosts can be automatically added to the remaining scans. |
| **brute** | Executes scripts that try to log in to the respective service by brute-forcing with credentials. |
| **default** | Default scripts executed by using the `-sC` option. |
| **discovery** | Evaluation of accessible services. |
| **dos** | Used to check services for denial of service vulnerabilities; used less frequently as it can harm services. |
| **exploit** | Tries to exploit known vulnerabilities for the scanned port. |
| **external** | Uses external services for further processing. |
| **fuzzer** | Identifies vulnerabilities and unexpected packet handling by sending different fields, which can take much time. |
| **intrusive** | Intrusive scripts that could negatively affect the target system. |
| **malware** | Checks if malware infects the target system. |
| **safe** | Defensive scripts that do not perform intrusive and destructive access. |
| **version** | Extension for service detection. |
| **vuln** | Identification of specific vulnerabilities. |

## Usage Examples

Run default scripts:

```bash
sudo nmap <TARGET_IP> -sC
```

Run scripts from a specific category:

```bash
sudo nmap <TARGET_IP> --script <CATEGORY>
```

Run specific scripts:

```bash
sudo nmap <TARGET_IP> --script <SCRIPT_NAME>
```

## Verification

Add `-v` for detailed script output, or `--script-trace` to inspect the exact packets a script exchanges with the target:

```bash
sudo nmap <TARGET_IP> --script <SCRIPT_NAME> -v --script-trace
```

## Related Notes

- [[Nmap Cheatsheet]]
- [[Firewall & IDS, IPS Evasion]]
- [[Modern Stealth]]
