### Basic Mapping Of Infra

Get certificate information from crt.sh:

```bash
curl -s https://crt.sh/\?q\=DNS\&output\=json | jq .
```

Filter based on unique subdomains:

```bash
curl -s https://crt.sh/\?q\=DNS\&output\=json | jq . | grep name | cut -d":" -f2 | grep -v "CN=" | cut -d'"' -f2 | awk '{gsub(/\\n/,"\n");}1;' | sort -u
```

Check which hosts are directly accessible to the internet and which to third party providers:

```bash
for i in $(cat subdomainlist);do host $i | grep "has address" | grep DNS | cut -d" " -f1,4;done
```

Use shodan to check services open on ip's:

```bash
for i in $(cat subdomainlist);do host $i | grep "has address" | grep DNS | cut -d" " -f4 >> ip-addresses.txt;done
```

```bash
for i in $(cat ip-addresses.txt);do shodan host $i;done
```

### FTP

Anonymous login:

```bash
ftp <IP>
```

### SMB

Connecting with a null session and listing shares:

```bash
smbclient -N -L //<IP>
```

Connecting to a specific share:

```bash
smbclient //<IP>/<Share>
```

rpcclient connection to perform MS-RPC functions over smb:

```bash
rpcclient -U "" <IP>
```

SMBMap:

```bash
smbmap -H <IP>
```

CrackMapExec:

```bash
crackmapexec smb <IP> --shares -u '' -p ''
```

### NFS

Show Available NFS Shares:

```bash
showmount -e <IP>
```

Mounting NFS Share:

```bash
mkdir <DIR> 
sudo mount -t nfs <IP>:/ ./<DIR>/ -o nolock
cd <DIR>
tree .
```

List Contents with Usernames & Group Names:

```bash
ls -l mnt/nfs/
```

List Contents with UIDs & GUIDs:

```bash
ls -n mnt/nfs/
```

Unmounting:

```bash
sudo umount ./<DIR>
```

### DNS

DIG - NS Query:

```bash
dig ns <DOMAIN> @<DNS_SERVER_IP>
```

DIG - Version Query:

```bash
dig CH TXT version.bind @<IP>
```

DIG - ANY Query:

```bash
dig any <DOMAIN> @<DNS_SERVER_IP>
```

DIG - AXFR Zone Transfer:

```bash
dig axfr <DOMAIN> @<DNS_SERVER_IP>
```

Subdomain Brute Forcing:

```bash
dnsenum --dnsserver <DNS_SERVER_IP> --enum -p 0 -s 0 -o subdomains.txt -f /opt/useful/seclists/Discovery/DNS/subdomains-top1million-110000.txt <DOMAIN>
```

### SMTP

[SMTP Status Codes Reference](https://serversmtp.com/smtp-error/)

SMTP Commands (Partial):

| **Command**    | **Description**                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------ |
| **AUTH PLAIN** | AUTH is a service extension used to authenticate the client.                                     |
| **HELO**       | The client logs in with its computer name and thus starts the session.                           |
| **MAIL FROM**  | The client names the email sender.                                                               |
| **RCPT TO**    | The client names the email recipient.                                                            |
| **DATA**       | The client initiates the transmission of the email.                                              |
| **RSET**       | The client aborts the initiated transmission but keeps the connection between client and server. |
| **VRFY**       | The client checks if a mailbox is available for message transfer.                                |
| **EXPN**       | The client also checks if a mailbox is available for messaging with this command.                |
| **NOOP**       | The client requests a response from the server to prevent disconnection due to time-out.         |
| **QUIT**       | The client terminates the session.                                                               |

To interact with an SMTP server, we can use the `telnet` tool to initialize a TCP connection with the SMTP server. The actual initialization of the session is done with the command `HELO` or `EHLO`.

#### Telnet - HELO/EHLO

```bash
telnet 10.129.14.128 25 

Trying 10.129.14.128... 
Connected to 10.129.14.128. 
Escape character is '^]'. 
220 ESMTP Server 

HELO mail1.inlanefreight.htb 

250 mail1.inlanefreight.htb 
EHLO mail1 
250-mail1.inlanefreight.htb 
250-PIPELINING 
250-SIZE 10240000 
250-ETRN 
250-ENHANCEDSTATUSCODES 
250-8BITMIME 
250-DSN 
250-SMTPUTF8 
250 CHUNKING
```

##### Telnet - VRFY

The command `VRFY` can be used to enumerate existing users on the system. However, this does not always work. Depending on how the SMTP server is configured, the SMTP server may issue `code 252` and confirm the existence of a user that does not exist on the system.

```bash
telnet 10.129.14.128 25 
Trying 10.129.14.128... 
Connected to 10.129.14.128. 
Escape character is '^]'. 
220 ESMTP Server VRFY root 
252 2.0.0 root VRFY cry0l1t3 
252 2.0.0 cry0l1t3 VRFY testuser 
252 2.0.0 testuser VRFY aaaaaaaaaaaaaaaaaaaaaaaaaaaa 
252 2.0.0 aaaaaaaaaaaaaaaaaaaaaaaaaaa
```

#### Telnet - Send

```bash
telnet 10.129.14.128 25 
Trying 10.129.14.128... 
Connected to 10.129.14.128. 
Escape character is '^]'. 
220 ESMTP Server 
EHLO inlanefreight.htb 
250-mail1.inlanefreight.htb 
250-PIPELINING 
250-SIZE 10240000 
250-ETRN 
250-ENHANCEDSTATUSCODES 
250-8BITMIME 
250-DSN 
250-SMTPUTF8 
250 CHUNKING 

MAIL FROM: <cry0l1t3@inlanefreight.htb> 

250 2.1.0 Ok 

RCPT TO: <mrb3n@inlanefreight.htb> NOTIFY=success,failure 

250 2.1.5 Ok 

DATA 
354 End data with <CR><LF>.<CR><LF> 

From: <cry0l1t3@inlanefreight.htb> 
To: <mrb3n@inlanefreight.htb> 
Subject: DB Date: Tue, 28 Sept 2021 16:32:51 +0200 

Hey man, I am trying to access our XY-DB but the creds don\'t work. Did you make any changes there?. 

250 2.0.0 Ok: queued as 6E1CF1681AB 

QUIT 

221 2.0.0 Bye 
Connection closed by foreign host.
```

##### Nmap - SMTP Commands

The default Nmap scripts include `smtp-commands`, which uses the `EHLO` command to list all possible commands that can be executed on the target SMTP server:

```bash
sudo nmap <IP> -p25 --script smtp-commands -v
```

##### Nmap - Open Relay

```bash
sudo nmap <IP> -p25 --script smtp-open-relay -v
```

##### Enumerate SMTP Users

```bash
smtp-user-enum -w 15 -U <WORDLIST TXT FILE> -t <IP>
```

### IMAP / POP3

By default, ports `110` and `995` are used for POP3, and ports `143` and `993` are used for IMAP. The higher ports (`993` and `995`) use TLS/SSL to encrypt the communication between the client and server.
#### IMAP Commands

| **Command**                                 | **Description**                                                                                           |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `LOGIN username password`                   | User's login.                                                                                             |
| `LIST "" *`                                 | Lists all directories.                                                                                    |
| `CREATE "INBOX"`                            | Creates a mailbox with a specified name.                                                                  |
| `DELETE "INBOX"`                            | Deletes a mailbox.                                                                                        |
| `RENAME "ToRead" "Important"`               | Renames a mailbox.                                                                                        |
| `LSUB "" *`                                 | Returns a subset of names from the set of names that the User has declared as being active or subscribed. |
| `SELECT INBOX`                              | Selects a mailbox so that messages in the mailbox can be accessed.                                        |
| `UNSELECT INBOX`                            | Exits the selected mailbox.                                                                               |
| ```STATUS INBOX (MESSAGES UNSEEN RECENT)``` | Queries a specific folder for metrics like total message count, unread messages, and recent arrivals      |
| ```SEARCH ALL```                            | Search for message criteria (e.g., ALL or UNSEEN) to get a list of message sequence numbers or UIDs.      |
| `FETCH <ID> all`                            | Retrieves data associated with a message in the mailbox.                                                  |
| ```FETCH <ID> (BODY[])```                   | Get content of email message using it's ID.                                                               |
| `CLOSE`                                     | Removes all messages with the Deleted flag set.                                                           |
| `LOGOUT`                                    | Closes the connection with the IMAP server.                                                               |

#### POP3 Commands

| **Command**     | **Description**                                             |
| --------------- | ----------------------------------------------------------- |
| `USER username` | Identifies the user.                                        |
| `PASS password` | Authentication of the user using its password.              |
| `STAT`          | Requests the number of saved emails from the server.        |
| `LIST`          | Requests from the server the number and size of all emails. |
| `RETR id`       | Requests the server to deliver the requested email by ID.   |
| `DELE id`       | Requests the server to delete the requested email by ID.    |
| `CAPA`          | Requests the server to display the server capabilities.     |
| `RSET`          | Requests the server to reset the transmitted information.   |
| `QUIT`          | Closes the connection with the POP3 server.                 |
##### CURL - Interacting With IMAP Server

```bash
curl -k 'imaps://<IP>' --user <USER>:<PASS> -v
```

##### OpenSSL - TLS Encrypted Interaction POP3

```bash
openssl s_client -connect <IP>:pop3s
```

##### OpenSSL - TLS Encrypted Interaction IMAP

```bash
openssl s_client -connect <IP>:imaps
```

### SNMP

##### Tool Comparison Table (Partial)

| **Tool**          | **Primary Purpose**                                       | **How It Works**                                                                                            | **Do You Need the Community String?** | **Speed / Scope**                     |
| ----------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------- |
| **`onesixtyone`** | Guessing / Brute-forcing community strings                | Floods UDP port 161 with a dictionary wordlist to rapidly test common default credentials.                  | **No** (It tests a wordlist)          | Extremely fast burst across IPs/words |
| **`snmpwalk`**    | Deeply dumping data from **one** host                     | Sequentially queries (`GETNEXT`) the target down the MIB tree branch-by-branch to extract full system data. | **Yes**                               | Slower, thorough, sequential          |
| **`braa`**        | Querying specific OIDs across **many** hosts concurrently | Fires parallel, simultaneous UDP requests for specific OIDs or wildcards across multiple targets at once.   | **Yes**                               | Extremely fast parallel queries       |

##### SNMPwalk

```bash
snmpwalk -v2c -c <COMMUNITY STRING> <IP>
```

The default community string is `public`.
##### OneSixtyOne

```bash
onesixtyone -c <SNMP CHALLENGE WORDLIST> <IP>
```

##### BRAA

```bash
braa <community string>@<IP>:.1.3.6.*
```

### IPMI

##### Getting Version With NMAP

```bash
sudo nmap -sU --script ipmi-version -p 623 <IP>
```

##### Default Creds For Common Products

| **Product**         | **Username**    | **Password**                                                  |
| ------------------- | --------------- | ------------------------------------------------------------- |
| **Dell iDRAC**      | `root`          | `calvin`                                                      |
| **HP iLO**          | `Administrator` | Randomized 8-character string (numbers and uppercase letters) |
| **Supermicro IPMI** | `ADMIN`         | `ADMIN`                                                       |
##### RAKP Password Flaw

If default credentials do not work to access a BMC, we can turn to a [flaw](https://web.archive.org/web/20260421071724/http://fish2.com/ipmi/remote-pw-cracking.html) in the RAKP protocol in IPMI 2.0. During the authentication process, the server sends a salted SHA1 or MD5 hash of the user's password to the client before authentication takes place. This can be leveraged to obtain the password hash for ANY valid user account on the BMC. These password hashes can then be cracked offline. There is no direct "fix" to this issue because the flaw is a critical component of the IPMI specification.

Using a Metasploit module:

```bash
use auxiliary/scanner/ipmi/ipmi_dumphashes 
set RHOSTS <target-ip>
set OUTPUT_HASHCAT_FILE TRUE 
run
```

The extracted hashes are formatted as `$ipmilan$v2...` and can be cracked using GPU acceleration.

Standard dictionary attack (mode 7300):

```bash
hashcat -m 7300 -a 0 ipmi_hashes.txt wordlist.txt
```

Mask Attack (Targeting Known Factory Defaults):

If dealing with a vendor like HP iLO using predictable patterns, a mask attack can exhaustively search permutations instantly (This tries all combinations of upper case letters and numbers for an eight-character password):

```bash
hashcat -m 7300 ipmi_hashes.txt -a 3 ?1?1?1?1?1?1?1?1 -1 ?d?u
```

#### Common Ports List

| **Service / Protocol** | **Port(s)**       | **Transport** | **Description / Common Use**                                                            |
| ---------------------- | ----------------- | ------------- | --------------------------------------------------------------------------------------- |
| **FTP**                | 20, 21            | TCP           | File Transfer Protocol for transferring files (Port 21 control, Port 20 data)           |
| **SSH**                | 22                | TCP           | Secure Shell for remote command-line login and administrative access                    |
| **SMTP**               | 25                | TCP           | Simple Mail Transfer Protocol for routing email                                         |
| **DNS**                | 53                | TCP / UDP     | Domain Name System for resolving hostnames to IP addresses                              |
| **POP3**               | 110               | TCP           | Post Office Protocol version 3 for retrieving email                                     |
| **IMAP**               | 143               | TCP           | Internet Message Access Protocol for managing and retrieving email                      |
| **SNMP**               | 161, 162          | UDP           | Simple Network Management Protocol for monitoring network devices (161 agent, 162 trap) |
| **SMB**                | 445 (and 135-139) | TCP           | Server Message Block for sharing files, printers, and serial ports in Windows networks  |
| **NFS**                | 2049              | TCP / UDP     | Network File System for sharing directories over a network                              |
| **MSSQL**              | 1433              | TCP           | Microsoft SQL Server database engine                                                    |
| **Oracle TNS**         | 1521              | TCP           | Oracle Net Services listener for database connections                                   |
| **IMAPS**              | 993               | TCP           | IMAP secured over TLS/SSL                                                               |
| **POP3S**              | 995               | TCP           | POP3 secured over TLS/SSL                                                               |
| **MySQL**              | 3306              | TCP           | Open-source relational database management system                                       |
| **RDP**                | 3389              | TCP / UDP     | Remote Desktop Protocol for managing Windows environments graphically                   |
| **IPMI (BMC)**         | 623               | UDP           | Intelligent Platform Management Interface for out-of-band hardware management           |
