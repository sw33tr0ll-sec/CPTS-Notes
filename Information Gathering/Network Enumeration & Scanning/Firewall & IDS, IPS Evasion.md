---
module: Information Gathering
category: methodology
os: [linux]
tags:
  - cpts
  - nmap
  - firewall
  - ids
  - ips
  - evasion
  - scanning
---

# Firewall & IDS/IPS Evasion

Techniques for interpreting filtered ports, detecting IDS/IPS behavior, and adjusting Nmap scans to validate firewall rules or bypass weak filtering controls during authorized assessments.

## Determine Firewalls and Their Rules

We already know that when a port is shown as filtered, it can have several reasons. In most cases, firewalls have certain rules set to handle specific connections. The packets can either be `dropped`, or `rejected`. The `dropped` packets are ignored, and no response is returned from the host.

This is different for rejected packets, which elicit an explicit response. TCP packets are returned with an RST flag, while ICMP can contain different types of error codes.

Such errors include:

- Net Unreachable
- Net Prohibited
- Host Unreachable
- Host Prohibited
- Port Unreachable
- Proto Unreachable

Nmap's TCP ACK scan (`-sA`) method is much harder to filter for firewalls and IDS/IPS systems than regular SYN (`-sS`) or Connect scans (`-sT`) because they only send a TCP packet with only the `ACK` flag. When a port is closed or open, the host must respond with an `RST` flag. Unlike outgoing connections, all connection attempts (with the `SYN` flag) from external networks are usually blocked by firewalls. However, the packets with the `ACK` flag are often passed by the firewall because the firewall cannot determine whether the connection was first established from the external network or the internal network. If a packet gets through and the host responds with an **RST**, Nmap knows the port is **unfiltered** (though it can't tell if it's open or closed, it knows a firewall isn't blocking it). If no response comes back (timeout), the packet was likely **dropped** by a firewall, marking the port as **filtered**.

## Detect IDS/IPS

Unlike firewalls and their rules, the detection of IDS/IPS systems is much more difficult because these are passive traffic monitoring systems. `IDS systems` examine all connections between hosts. If the IDS finds packets containing the defined contents or specifications, the administrator is notified and takes appropriate action in the worst case.

`IPS systems` take measures configured by the administrator independently to prevent potential attacks automatically. It is essential to know that IDS and IPS are different applications and that IPS serves as a complement to IDS.

Several virtual private servers (`VPS`) with different IP addresses are recommended to determine whether such systems are on the target network during a penetration test. If the administrator detects such a potential attack on the target network, the first step is to block the IP address from which the potential attack comes.

## Decoys

There are cases in which administrators block specific subnets from different regions in principle. This prevents any access to the target network. Another example is when IPS should block us. For this reason, the Decoy scanning method (`-D`) is the right choice. With this method, Nmap generates various random IP addresses inserted into the IP header to disguise the origin of the packet sent. With this method, we can generate random (`RND`) a specific number (for example: `5`) of IP addresses separated by a colon (`:`). Our real IP address is then randomly placed between the generated IP addresses. In the next example, our real IP address is therefore placed in the second position. Another critical point is that the decoys must be alive. Otherwise, the service on the target may be unreachable due to SYN-flooding security mechanisms. The spoofed packets are often filtered out by ISPs and routers, even though they come from the same network range. Therefore, we can also specify our VPS servers' IP addresses and use them in combination with "`IP ID`" manipulation in the IP headers to scan the target.

Another scenario would be that only individual subnets would not have access to the server's specific services. So we can also manually specify the source IP address (`-S`) to test if we get better results with this one. Decoys can be used for SYN, ACK, ICMP scans, and OS detection scans.

## DNS Proxying

By default, `Nmap` performs a reverse DNS resolution unless otherwise specified to find more important information about our target. These DNS queries are also passed in most cases because the given web server is supposed to be found and visited. The DNS queries are made over the `UDP port 53`. The `TCP port 53` was previously only used for the so-called "`Zone transfers`" between the DNS servers or data transfer larger than 512 bytes. More and more, this is changing due to IPv6 and DNSSEC expansions. These changes cause many DNS requests to be made via TCP port 53.

However, `Nmap` still gives us a way to specify DNS servers ourselves (`--dns-server <ns>,<ns>`). This method could be fundamental to us if we are in a demilitarized zone (`DMZ`). The company's DNS servers are usually more trusted than those from the Internet. So, for example, we could use them to interact with the hosts of the internal network. As another example, we can use `TCP port 53` as a source port (`--source-port`) for our scans. If the administrator uses the firewall to control this port and does not filter IDS/IPS properly, our TCP packets will be trusted and passed through.

## Firewall & Port Scans

### Standard SYN Scan (Baseline)

```bash
sudo nmap <target_ip> -p <ports> -sS -Pn -n --disable-arp-ping --packet-trace
```

- **Purpose:** Determines open, closed, or filtered ports via the standard 3-way handshake initiation.

### TCP ACK Scan (`-sA`)

```bash
sudo nmap <target_ip> -p <ports> -sA -Pn -n --disable-arp-ping --packet-trace
```

- **Purpose:** Bypasses basic stateful firewalls by sending raw `ACK` packets. Unfiltered ports respond with an `RST` flag, whereas dropped packets indicate a filtered port.

## Evasion Techniques: Decoys & Spoofing

### Decoy Scan (`-D`)

```bash
sudo nmap <target_ip> -p <port> -sS -Pn -n --disable-arp-ping --packet-trace -D RND:5
```

- **Purpose:** Disguises your real IP address by mixing it into a sequence of randomly generated decoy source IPs. _(Note: Ensure decoy IPs are live hosts to avoid triggering a SYN-flood defense)._

### Spoofed Source IP Scan (`-S`)

```bash
sudo nmap <target_ip> -n -Pn -p <port> -O -S <source_ip> -e tun0
```

- **Purpose:** Forces Nmap to execute scans and OS detection while impersonating a specific internal source IP address, routed through a designated interface (such as a local VPN interface).

## Port Spoofing & Firewall Evasion (DNS Port Abuse)

### SYN Scan from DNS Port 53 (`--source-port`)

```bash
sudo nmap <target_ip> -p <port> -sS -Pn -n --disable-arp-ping --packet-trace --source-port 53
```

- **Purpose:** Tricks firewalls and IDS/IPS into trusting scanning traffic by spoofing the source port to **Port 53 (DNS)**, which is frequently left unfiltered by administrative oversight.

### Multi-Protocol Fast Scan via Port 53 (TCP + UDP + Version Detection)

```bash
sudo nmap -n -Pn -sU -sS -sV -F --disable-arp-ping --source-port 53 <target_ip>
```

## Verification

- Compare the `--reason` output of the baseline SYN scan (`-sS`) and the ACK scan (`-sA`) to confirm which ports are genuinely filtered versus simply closed.
- Use `--packet-trace` to verify that decoy (`-D`), spoofed-source (`-S`), and `--source-port` packets are actually leaving your system as intended.
- Re-run a scan from a second source IP/VPS to confirm whether an IDS/IPS is blocking based on the origin address.

## Related Notes

- [[Nmap Cheatsheet]]
- [[Nmap Scripting Engine (NSE)]]
- [[Modern Stealth]]
