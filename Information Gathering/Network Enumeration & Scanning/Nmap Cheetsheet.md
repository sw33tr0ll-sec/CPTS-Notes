
## 1. Fast 2-Step Scanning Workflow

### Step 1: Quick Full TCP Port Sweep

Scan all 65,535 ports at high speed to find open ports without waiting on service probes.

```bash
sudo nmap -p- --min-rate 5000 -sS -n -Pn --disable-arp-ping <TARGET_IP> -oA nmap_all_ports
```

- `-p-` : Scans all 65,535 ports.
- `--min-rate 5000` : Sends at least 5,000 packets/sec (speeds up full scans).
- `-sS` : Fast TCP SYN scan.
- `-n` : Disables reverse DNS lookup (saves time).
- `-Pn` : Skips ping probe (assumes host is up).
- `--disable-arp-ping` : Skips local ARP host discovery (crucial when pivoting through Ligolo/Chisel).
- `-oA nmap_all_ports` : Saves output in all formats (`.nmap`, `.gnmap`, `.xml`).

### Step 2: Auto-Extract Open Ports & Deep Scan

Run this Bash command to pull the open ports from Step 1 and launch deep service/script scans automatically:

```bash
ports=$(grep -oP '\d{1,5}/open' nmap_all_ports.gnmap | cut -d'/' -f1 | tr '\n' ',' | sed 's/,$//')
sudo nmap -p$ports -sCV -n -Pn --reason <TARGET_IP> -oA nmap_detailed
```

- `-sCV` : Runs standard NSE scripts (`-sC`) and service version detection (`-sV`).
- `--reason` : Shows **why** a port is marked open/closed/filtered (e.g., `syn-ack`, `conn-refused`, `no-response`).
## 2. Essential Nmap Flags Quick Reference

| **Flag**                         | **Category**    | **Purpose**                                                                                                 |
| -------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------- |
| `-p-`                            | Port Target     | Scan all 65,535 ports.                                                                                      |
| `-p 80,443`                      | Port Target     | Scan specific ports.                                                                                        |
| `-sS`                            | Scan Type       | Fast TCP SYN scan (requires root).                                                                          |
| `-sT`                            | Scan Type       | TCP Connect scan (unprivileged fallback).                                                                   |
| `-sU`                            | Scan Type       | UDP scan.                                                                                                   |
| `-sCV`                           | Enumeration     | Combines default scripts (`-sC`) and version detection (`-sV`).                                             |
| `-n`                             | Speed / Stealth | Disables DNS resolution.                                                                                    |
| `-Pn`                            | Discovery       | Disables ICMP ping host discovery.                                                                          |
| `--disable-arp-ping`             | Discovery       | Disables ARP host discovery (essential for pivot tunnels).                                                  |
| `--min-rate 5000`                | Speed           | Sets minimum packet rate.                                                                                   |
| `--reason`                       | Troubleshooting | Displays exact response packet type (e.g., `syn-ack`, `rst`).                                               |
| `--packet-trace`                 | Troubleshooting | Prints every packet sent/received in real time (debugging).                                                 |
| `-oA <name>`                     | Logging         | Saves results in all 3 formats (`.nmap`, `.gnmap`, `.xml`).                                                 |
| `-oN <name>`                     | Logging         | Save results as `.nmap`.                                                                                    |
| `-oG <name>`                     | Logging         | Save results as `.gnmap`.                                                                                   |
| `-oX <name>`                     | Logging         | Save results as `.xml`. You may convert to html after using this: ```xsltproc target.xml -o target.html```. |
| ```--stats-every=5s```           | Troubleshooting | Shows the progress of the scan every 5 seconds.                                                             |
| ```-v```                         | Troubleshooting | Increases the verbosity of the scan, which displays more detailed information.                              |
| ```--initial-rtt-timeout 50ms``` | Performance     | Sets the specified time value as initial RTT timeout.                                                       |
| ```--max-rtt-timeout 100ms```    | Performance     | Sets the specified time value as maximum RTT timeout.                                                       |
| ```--max-retries 0```            | Performance     | Sets the number of retries that will be performed during the scan.                                          |
| ```--min-rate 300```             | Performance     | Sets the minimum number of packets to be sent per second.                                                   |
| ```-T 5```                       | Performance     | Specifies the insane timing template.                                                                       |
| `-D RND:<num>`                   | Bypass          | Generates a specified number of **random decoy IP addresses** (e.g., `-D RND:5`).                           |
| `-S <ip>`                        | Bypass          | Sets a **custom source IP address** for packets.                                                            |
| `-e <interface>`                 | Bypass          | Specifies the network interface to route traffic through (e.g., `-e tun0`).                                 |
| `--dns-server <ns>`              | Bypass          | Specifies custom DNS servers for name resolution queries.                                                   |
| `--source-port <port>`           | Bypass          | Forces Nmap to send packets from a specific **source port** (e.g., `--source-port 53`).                     |

## 3. Targeted UDP Scanning

UDP scans are slow because closed ports are rate-limited. Keep it focused:

```bash
# Fast Top-20 UDP Ports
sudo nmap -sU --top-ports 20 --min-rate 2000 -n -Pn <TARGET_IP> -oA nmap_udp_top20

# Key CPTS / AD UDP Ports (DNS, Kerberos, NTP, SNMP, LDAP)
sudo nmap -sU -p 53,88,123,161,389 -n -Pn <TARGET_IP> -oA nmap_udp_key
```

## 4. Port-Specific Enumeration Commands

### SMB (Ports 139 / 445)

```bash
sudo nmap -p 139,445 --script "smb-enum-* or smb-vuln-*" <TARGET_IP>
```

### HTTP / Web (Ports 80 / 443 / 8080)

```bash
sudo nmap -p 80,443 --script "http-enum,http-title,http-methods,http-robots.txt" <TARGET_IP>
```

### SNMP (Port 161 UDP)

```bash
sudo nmap -sU -p 161 --script "snmp-brute,snmp-processes,snmp-sysdescr" <TARGET_IP>
```

### MSSQL (Port 1433)

```bash
sudo nmap -p 1433 --script "ms-sql-info,ms-sql-empty-password,ms-sql-ntlm-info" <TARGET_IP>
```

## 5. Debugging & Pivoting Tips

- **Scanning through a tunnel/pivot?** Always include `-n -Pn --disable-arp-ping`. Otherwise, Nmap's ARP/ping lookups will fail or hang over proxy tools like Ligolo-ng or Chisel.
- **Scan hanging or showing zero open ports?** Add `--packet-trace` to verify if packets are actually leaving your system and hitting the target
- **Uncertain why a port shows filtered?** Use `--reason` to check if you received a `no-response` (dropped by firewall) or an ICMP error packet.