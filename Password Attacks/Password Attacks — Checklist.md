---
module: Password Attacks
category: checklist
os:
  - linux
  - windows
tags:
  - cpts
  - password-attacks
  - checklist
  - cracking
  - credential-hunting
  - pass-the-hash
  - pass-the-ticket
  - ad-cs
---

# Password Attacks — Checklist

High-level workflow checklist for the Password Attacks module. Use the linked cheatsheets for commands and syntax.

**Related:** [[Password Attacks - Assessment Cheatsheet|Password Attacks - Assessment Cheatsheet]] · [[Password Cracking Cheatsheet|Password Cracking Cheatsheet]] · [[Network Services — Password Attacks Cheatsheet]] · [[Extracting Passwords From The Network]] · [[Linux — Password Attacks Cheatsheet]] · [[Windows — Password Attacks Cheatsheet]] · [[Pass-the-Hash (PtH), Pass-the-Ticket (PtT) & Pass-the-Certificate (PtC) — Cheat Sheet]]

---

## 1. Scope & Setup

- [ ] Confirm in-scope targets, accounts, and rules of engagement.
- [ ] Identify target OS/services (SMB, RDP, WinRM, SSH, FTP, HTTP, LDAP, MSSQL, etc.).
- [ ] Prepare wordlists/mutation rules (`rockyou`, `cewl`, Hashcat rules, username lists).
- [ ] Note domain context (domain name, DC/CA IPs, DNS/hosts entries, clock sync for Kerberos).

## 2. Remote Service Attacks

- [ ] Enumerate exposed services and auth methods (password, NTLM, Kerberos, certificates).
- [ ] Try default/common credentials where appropriate.
- [ ] Perform targeted password spraying/brute force (mind lockout policy).
- [ ] Check for credential reuse across services/hosts.
- [ ] Capture/validate successful creds and test access (`smbclient`, `evil-winrm`, `xfreerdp`, `ssh`, SQL, etc.).

## 3. Network Credential Capture / Extraction

- [ ] Inspect network traffic/captures for cleartext or crackable auth material.
- [ ] Extract hashes/credentials from captured protocols where possible.
- [ ] Identify hash type before cracking (`hashid`, Hashcat mode, JtR format).

## 4. Password Cracking & Mutation

- [ ] Build a targeted wordlist (company/site terms, usernames, season/year patterns).
- [ ] Apply mutations/rules (Hashcat rules, masks, username anarchy where relevant).
- [ ] Crack captured hashes offline; record plaintext + hash + source.
- [ ] Re-test cracked creds for reuse/local admin/domain access.

## 5. Linux Local Attacks / Credential Hunting

- [ ] Enumerate users, groups, sudo rights, readable sensitive files, and interesting home dirs.
- [ ] Check shell history/startup files (`.bash_history`, `.bashrc`, `.bash_profile`) for typed passwords/tokens.
- [ ] Search config files (`.conf`, `.config`, `.cnf`) for credential keywords (`user`, `password`, `pass`).
- [ ] Search for databases/dumps (`.sql`, `.db`, `.*db`) and notes/scripts (`.txt`, `.py`, `.sh`, `.pl`, `.go`, `.jar`, `.c`).
- [ ] Enumerate cron jobs (`/etc/crontab`, `/etc/cron.*`, per-user crontabs) for hardcoded creds or writable scripts.
- [ ] Review logs for auth/sudo activity (`/var/log/auth.log`, `secure`, `syslog`, etc.).
- [ ] Hunt browser/key material (Firefox `logins.json`/`key4.db`, SSH keys, VPN/wifi/db creds).
- [ ] If root: extract local hashes (`/etc/passwd` + `/etc/shadow`) and `unshadow` for offline cracking.
- [ ] Crack extracted hashes (verify hash format first; e.g. SHA-512 crypt `$6$` = Hashcat `-m 1800`).
- [ ] If root and processes are active: try in-memory extraction (`mimipenguin`, `LaZagne all`).
- [ ] Decrypt browser creds where possible (`firefox_decrypt.py`).
- [ ] If domain-joined: check `realm list`, SSSD/winbind, keytabs (`klist -k`), ccaches (`KRB5CCNAME`, `/tmp/krb5cc_*`).
- [ ] Cleanup temp dumps/cracking outputs (`/tmp/passwd.bak`, `shadow.bak`, `unshadowed.*`, tool logs).

## 6. Windows Local Attacks / Credential Hunting

- [ ] Enumerate users, groups, local admin membership, sessions, privileges, and installed software.
- [ ] Hunt for creds in files/scripts/configs/notes, PowerShell history, unattended/install files, and shares.
- [ ] Check Credential Manager / Windows Vault locations (`AppData\...\Vault`, `Credentials`, `Policy.vpol`).
- [ ] Harvest saved creds where possible (`cmdkey /list`, `runas /savecred`, browser/DPAPI material).

### SAM / LSA / SECURITY hive dumping (local)

- [ ] If local admin: save registry hives (`reg.exe save hklm\sam`, `hklm\system`, `hklm\security`).
- [ ] Exfiltrate hives safely (SMB share / controlled transfer).
- [ ] Extract hashes offline with `secretsdump.py -sam -security -system LOCAL`.
- [ ] Identify hash types (local NTLM, DCC2/MSCache2) and crack as needed (Hashcat `-m 1000` NTLM, `-m 2100` DCC2).

### Remote SAM / LSA dumping (authenticated)

- [ ] With valid admin creds/hash: dump SAM/LSA remotely (`nxc smb --sam --lsa --local-auth` / `secretsdump`).
- [ ] Consider DCSync only when in scope and replication rights are available.

### LSASS dump & credential extraction

- [ ] If elevated: obtain LSASS memory (`Task Manager` dump, `rundll32 comsvcs.dll MiniDump <PID> <out> full`, or approved tooling).
- [ ] Exfiltrate dump and parse offline (`pypykatz lsa minidump ...`).
- [ ] If running on-host with appropriate access: use Mimikatz/approved tool to extract creds/tickets/keys (expect AV/EDR friction).
- [ ] Look for NTLM hashes, cleartext (if present), Kerberos tickets, DPAPI-related material.

### DPAPI / browser / app credentials

- [ ] Identify DPAPI-protected material (Chrome/Edge Login Data, Credential Manager blobs, cert/private key stores).
- [ ] Decrypt with appropriate context (user/master key/SYSTEM as required; `mimikatz dpapi::...`, SharpChrome/DonPAPI/impacket-dpapi as appropriate).
- [ ] Extract browser-saved credentials where in scope.

### Windows credential hunting tools / tickets

- [ ] Run targeted tooling as appropriate (`LaZagne.exe all`, Seatbelt/SharpUp/winPEAS contextually, `findstr` searches).
- [ ] Enumerate Kerberos tickets/keys (`klist`, Rubeus, Mimikatz) for reuse/PtT/Pass-the-Key.
- [ ] Identify certificates/PFX files and private keys for Pass-the-Certificate opportunities.
- [ ] Validate findings (local vs domain account, privilege level, where reusable).

## 7. Pass-the-Hash (PtH)

- [ ] Confirm you have a valid NT hash and target username/domain context.
- [ ] Validate the hash against SMB/WinRM/RDP-accessible hosts (`nxc`, Impacket, `evil-winrm`).
- [ ] Check local-vs-domain account constraints (UAC `LocalAccountTokenFilterPolicy` for local non-RID500).
- [ ] Use the least-noisy execution path needed (`wmiexec`/`evil-winrm`/`psexec`/RDP as appropriate).
- [ ] Remember PtH gives network logon (type 3) — no free double-hop.

## 8. Pass-the-Ticket (PtT) / Pass-the-Key

- [ ] Export/find tickets (`.kirbi`, `.ccache`) or Kerberos keys (RC4/AES).
- [ ] Check ticket validity/scope (`klist`; SPN, expiry, clock skew).
- [ ] Convert format if needed (`.kirbi` <-> `.ccache`).
- [ ] Inject/use ticket (`Rubeus ptt`, `mimikatz kerberos::ptt`, `export KRB5CCNAME=...`).
- [ ] Prefer AES keys / Kerberos-native auth over NTLM downgrade when possible.
- [ ] For remote access, use Kerberos-capable tooling (`impacket -k -no-pass`, `evil-winrm -r`).

## 9. AD CS / Pass-the-Certificate (PtC)

- [ ] Enumerate AD CS for misconfigurations (`certipy find -vulnerable -enabled`).
- [ ] Identify CA host, web enrollment URL, templates, and reachable IP/DNS.
- [ ] Pick the abuse path (ESC1/ESC8/Shadow Credentials etc.) based on findings.

### ESC8 (NTLM relay to web enrollment)
- [ ] Confirm web enrollment is reachable and vulnerable (NTLM, no EPA/channel binding).
- [ ] Start relay to CA (`certipy relay` / `ntlmrelayx --adcs`) with the correct template:
  - [ ] `DomainController` for a DC machine account
  - [ ] `Machine`/`Computer` for a member server/workstation
  - [ ] `User`/`KerberosAuthentication` for a user
- [ ] Coerce a privileged victim to authenticate to your listener (PrinterBug/PetitPotam/Coercer/DFSCoerce).
- [ ] Capture issued certificate/PFX.

### Certificate -> TGT / hash
- [ ] Use PKINIT to authenticate with the cert (`certipy auth`, `gettgtpkinit.py`, Rubeus `asktgt`).
- [ ] Select the correct identity if multiple SANs are present.
- [ ] Save TGT (`.ccache`) and/or recover NT hash if needed.
- [ ] If PKINIT fails (`KDC_ERR_PADATA_TYPE_NOSUPP`), try Schannel/LDAPS path (PassTheCert).
- [ ] Watch for SID/mapping issues (KB5014754 strong binding) and clock skew.

## 10. Post-Access / Lateral Movement

- [ ] Use obtained creds/tickets to access the next target (PtH, PtT, WinRM, SMB, RDP, MSSQL).
- [ ] If you obtain a DC/machine account with replication rights, consider DCSync (only if in scope).
- [ ] Check for additional credential material on the new host and repeat the loop.
- [ ] Record evidence: source, account, hash/ticket/cert, target, and impact.

## 11. Cleanup & OPSEC

- [ ] Remove added users/services/tasks/artifacts you created.
- [ ] Purge/destroy tickets/ccaches used on assessment hosts (`klist purge`, `kdestroy`).
- [ ] Note noisy actions (service creation, RDP, relay coercion, cert issuance) for reporting.
- [ ] Preserve loot/report notes securely; do not leave sensitive material in unintended locations.
