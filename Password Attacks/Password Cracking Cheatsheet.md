---
module: Password Attacks
category: cheatsheet
os: [linux, windows]
tags:
  - cpts
  - password-attacks
  - cracking
  - hashcat
  - john
  - wordlists
---

# Password Cracking Cheatsheet

Reference for hashing, hash identification, John the Ripper, Hashcat, wordlist generation, and cracking protected files/volumes.

**Related:** [[Password Attacks - Assessment Cheatsheet|Password Attacks - Assessment Cheatsheet]] · [[Linux — Password Attacks Cheatsheet]] · [[Windows — Password Attacks Cheatsheet]] · [[Extracting Passwords From The Network]]

## Terminal Hashing (MD5, SHA-256, SHA-1)

Use `-n` with `echo` so no trailing newline (`\n`) is included in the hash calculation.

```bash
echo -n "<passphrase>" | md5sum
echo -n "<passphrase>" | sha256sum
echo -n "<passphrase>" | sha1sum
```

## Hash Identification (`hashid`)

Identify unknown hash types and map them to John the Ripper (`-j`) or Hashcat (`-m`) format IDs:

```bash
hashid -j 193069ceb0461e1d40d216e32c79c704
hashid -m 193069ceb0461e1d40d216e32c79c704
```

## John the Ripper (JtR)

### Cracking Modes

| **Mode** | **How It Works** | **Command** |
| --- | --- | --- |
| **Single Crack** | Rule-based mode best suited for Linux credentials; generates candidates from username, home directory, and GECOS fields (full name, room, phone). | `john --single passwd` |
| **Wordlist** | Dictionary attack testing every candidate in a wordlist against target hashes. | `john --wordlist=<wordlist_file> <hash_file>` |
| **Incremental** | Brute-force-style attack using Markov chains from `john.conf` character sets and lengths to try probable combinations first. | `john --incremental <hash_file>` |

### Extracting Hashes with `2john` Utilities

Convert password-protected files or captures into John-compatible hashes before cracking:

```bash
<tool> <file_to_crack> > file.hash
```

| **Tool** | **Target / File Type** |
| --- | --- |
| `pdf2john` | PDF documents |
| `ssh2john` | SSH private keys |
| `mscash2john` | MS Cash hashes |
| `keychain2john` | macOS / OS X keychain files |
| `rar2john` | RAR archives |
| `pfx2john` | PKCS#12 certificates/keystores |
| `truecrypt_volume2john` | TrueCrypt volumes |
| `keepass2john` | KeePass databases |
| `vncpcap2john` | VNC PCAP captures |
| `putty2john` | PuTTY private keys |
| `zip2john` | ZIP archives |
| `hccap2john` / `wpa2john` | WPA/WPA2 handshake captures |
| `office2john` | Microsoft Office documents |

_(Partial list; additional `*2john` scripts are included with John the Ripper.)_

## Hashcat

### Base Syntax

```bash
hashcat -a <ATTACK_MODE> -m <HASH_TYPE> <HASH_OR_FILE> [wordlist | rule | mask | ...]
```

- **`-a`**: Attack mode (e.g., `0` for straight/dictionary, `3` for mask/brute-force).
- **`-m`**: Hash mode/type ID (e.g., `0` for MD5).
- **`<HASH_OR_FILE>`**: Single hash string or a file containing hashes of the same type.
- **Trailing arguments**: Depend on the chosen attack mode.

### Dictionary Attack (`-a 0`)

```bash
hashcat -a 0 -m <HASH_FORMAT> <HASH> <WORDLIST>
hashcat -a 0 -m <HASH_FORMAT> <HASH> <WORDLIST> -r <RULESET>
```

- Default rule files are typically located in `/usr/share/hashcat/rules`.

### Mask Attack (`-a 3`)

Explicitly define the brute-force keyspace using built-in or custom character sets:

```bash
hashcat -a 3 -m <HASH_FORMAT> <HASH> <MASK>
```

#### Built-In Mask Charsets

| **Symbol** | **Character Set** |
| --- | --- |
| `?l` | Lowercase letters (`a`–`z`) |
| `?u` | Uppercase letters (`A`–`Z`) |
| `?d` | Digits (`0`–`9`) |
| `?h` | Lowercase hex (`0`–`9`, `a`–`f`) |
| `?H` | Uppercase hex (`0`–`9`, `A`–`F`) |
| `?s` | Special characters (space and ``!"#$%&'()*+,-./:;<=>?@[\]^_`{|}``) |
| `?a` | All of `?l` + `?u` + `?d` + `?s` |
| `?b` | Raw bytes (`0x00`–`0xff`) |

#### Custom Charsets (`-1` to `-4`)

Define up to four custom character sets and reference them as `?1` through `?4`:

```bash
hashcat -a 3 -m <HASH_FORMAT> <HASH> -1 '?ld' '?1?1?1?1?u?d'
```

### Hashcat Mutation Rules

| **Function** | **Description** |
| --- | --- |
| `:` | Do nothing |
| `l` | Lowercase all letters |
| `u` | Uppercase all letters |
| `c` | Capitalize the first letter and lowercase others |
| `sXY` | Replace all instances of X with Y |
| `$!` | Add the exclamation character at the end |

The complete syntax is documented in the official [Hashcat rule-based attack documentation](https://hashcat.net/wiki/doku.php?id=rule_based_attack).

Each rule is written on a new line and determines how a given word should be transformed.

Using a custom rule file:

```bash
hashcat --force password.list -r custom.rule --stdout | sort -u > mut_password.list
```

`mut_password.list` in this example, contains the mutated password variants.

## CeWL - Custom Word List Generator

CeWL is a ruby app which spiders a given URL to a specified depth, optionally following external links, and returns a list of words which can then be used for password crackers such as John the Ripper.

We specify some parameters, like the depth to spider (`-d`), the minimum length of the word (`-m`), the storage of the found words in lowercase (`--lowercase`), as well as the file where we want to store the results (`-w`).

Example usage:

```bash
cewl https://www.inlanefreight.com -d 4 -m 6 --lowercase -w inlane.wordlist
```

## OpenSSL

When cracking OpenSSL encrypted files, we may encounter various challenges, including numerous false positives or complete failure to identify the correct password. To mitigate this, a more reliable approach is to use the `openssl` tool within a `for` loop that attempts to extract the contents directly, succeeding only if the correct password is found.

```bash
for i in $(cat rockyou.txt);do openssl enc -aes-256-cbc -d -in GZIP.gzip -k $i 2>/dev/null| tar xz;done
```

## BitLocker

[BitLocker](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-device-encryption-overview-windows-10) is a full-disk encryption feature developed by Microsoft for the Windows operating system. Available since Windows Vista, it uses the `AES` encryption algorithm with either 128-bit or 256-bit key lengths. If the password or PIN used for BitLocker is forgotten, decryption can still be performed using a recovery key—a 48-digit string generated during the setup process.

```bash
bitlocker2john -i Backup.vhd > backup.hashes
grep "bitlocker\$0" backup.hashes > backup.hash
hashcat -a 0 -m 22100 '$bitlocker$0$16$02b329c0453b9273f2fc1b927443b5fe$1048576$12$00b0a67f961dd80103000000$60$d59f37e70696f7eab6b8f95ae93bd53f3f7067d5e33c0394b3d8e2d1fdb885cb86c1b978f6cc12ed26de0889cd2196b0510bbcd2a8c89187ba8ec54f' /usr/share/wordlists/rockyou.txt
```

### Mounting BitLocker-Encrypted Drives in Linux

```bash
sudo apt-get install dislocker
sudo mkdir -p /media/bitlocker
sudo mkdir -p /media/bitlockermount
sudo losetup -f -P Backup.vhd
sudo dislocker <CREATED_LOOPBACK_DEVICE> -u<PASSWORD> -- /media/bitlocker
sudo mount -o loop /media/bitlocker/dislocker-file /media/bitlockermount
```

### Cleanup

```bash
sudo umount /media/bitlockermount
sudo umount /media/bitlocker
sudo losetup -d <CREATED_LOOPBACK_DEVICE>
sudo losetup -a
```

## Verification & Cleanup

- **Verify hash format before cracking:** Confirm the hash type/length and mode (`hashid`, `hashcat --identify` where available, or vendor docs) to avoid false negatives.
- **Verify cracked results:** Show recovered values and re-test only in-scope targets:

```bash
john <hash_file> --show
hashcat -m <HASH_TYPE> <HASH_OR_FILE> --show
```

- **Cleanup:** Remove extracted hashes, cracked outputs, and temporary mount points/files after use:

```bash
rm -f *.hash *.hashes *.cracked /tmp/unshadowed.*
```

## References

- [Hashcat Rule-Based Attack](https://hashcat.net/wiki/doku.php?id=rule_based_attack)
- [BitLocker Overview](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-device-encryption-overview-windows-10)
- [CeWL](https://github.com/digininja/CeWL)
- [John the Ripper](https://www.openwall.com/john/)
- [Hashcat](https://hashcat.net/hashcat/)
