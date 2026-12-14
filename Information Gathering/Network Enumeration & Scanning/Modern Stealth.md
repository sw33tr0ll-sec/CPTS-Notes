---
module: Information Gathering
category: methodology
tags:
  - cpts
  - stealth
  - evasion
  - scanning
  - detection
---

# Modern Stealth

To understand stealth in modern offensive security, we have to flip the concept on its head: **stealth is no longer a protocol trick; it is an engineering and operational challenge.**

In the 1990s, "stealth" meant exploiting subtle gaps in how operating systems implemented the TCP/IP stack (like SYN or Xmas scans). Today, every modern enterprise operates an automated **Detection and Response** apparatus (SIEM, EDR, XDR, NDR) designed specifically to detect protocol anomalies and statistical outliers.

True stealth today is the art of **blending in with baseline entropy** so your activity looks indistinguishable from normal user or system behavior.

## 1. The Physics of Detection: How Security Systems Catch You

To stay hidden, you must first understand the three mechanisms that security controls use to flag activity:

| **Detection Mechanism** | **How It Works** | **What Triggers It** |
| --- | --- | --- |
| **Signature-Based (IDS/IPS)** | Matches traffic patterns against a database of known signatures (e.g., Snort rules). | Standard Nmap user-agents, classic scan flag combos (Xmas/Null), default tool headers. |
| **Threshold-Based (Firewalls/SIEM)** | Triggers when an event counter exceeds a defined limit in a specific timeframe. | Scanning 1,000 ports in 5 seconds, sending 50 failed SSH login attempts in a minute. |
| **Behavioral / Anomaly-Based (NDR/XDR)** | Uses machine learning to build a baseline of "normal" network traffic and flags deviations. | A workstation talking to 20 internal subnets it has never contacted before, off-hours traffic spikes. |

## 2. The Mechanics of Modern Stealth

Modern offensive practitioners (Red Teams and APTs) achieve stealth across four distinct dimensions: **Time, Traffic, Topology, and Identity.**

```text
                         THE STEALTH MATRIX
  ┌───────────────────┬───────────────────┬───────────────────┐
  │     TEMPORAL      │      TRAFFIC      │    TOPOLOGICAL    │
  │   (Time/Rate)     │  (Data/Protocols) │    (Path/Decoy)   │
  ├───────────────────┼───────────────────┼───────────────────┤
  │ • Low & Slow      │ • Living off Land │ • Pivot Chains    │
  │ • Jitter          │ • Protocol Mimic  │ • Cloud Proxies   │
  │ • Business Hours  │ • Encrypted C2    │ • Decoy Traffic   │
  └───────────────────┴───────────────────┴───────────────────┘
```

### Dimension A: Temporal Stealth (Manipulating Time)

If you hit a host with 1,000 TCP connection requests in 2 seconds, you trigger threshold alerts regardless of the scan type. Temporal stealth dismantles this detection method:

- **Low and Slow Scanning:** Instead of scanning all ports at once, an operator might scan **one port every 15–30 minutes**. A 65,535-port scan could take weeks, but it will never cross an automated rate-limit threshold.
- **Randomized Jitter:** Security systems look for rigid, periodic patterns (e.g., a connection attempt precisely every 60 seconds). Adding random variations (e.g., wait 42s, then 110s, then 12s) disrupts time-series anomaly detection algorithms.
- **Business-Hour Alignment:** Performing reconnaissance or data transfers at 3:00 AM on a Sunday creates an obvious statistical outlier. Performing the same actions at 2:00 PM on a Tuesday blends seamlessly into business traffic volume.

### Dimension B: Traffic & Protocol Stealth (Manipulating Payload)

Modern defenders focus on packet contents and application behavior.

- **Protocol Abuse & Tunneling:** Instead of using non-standard ports or raw TCP flags, traffic is hidden inside legitimate, heavily used protocols.
  - _DNS Tunneling:_ Encoding commands and data into domain name lookups (`data.attacker.com`).
  - _HTTP/S C2 Beaconing:_ Formatting command-and-control (C2) communications to look like standard REST API calls, complete with realistic JSON payloads and browser headers.
- **Domain Fronting & Cloud Hiding:** Routing traffic through major Content Delivery Networks (CDNs) or legitimate service platforms (like AWS, Azure, or Cloudflare). To network monitoring tools, the traffic appears to be going to a trusted enterprise cloud service.

### Dimension C: Topological Stealth (Manipulating Path)

Originating all suspicious traffic from a single IP address makes blocking trivial.

- **Proxy Chains & Pivot Hosts:** An attacker rarely scans or attacks directly. They compromise a low-value host inside the network (or a residential IP proxy network) and tunnel all traffic through it.
- **Redirectors & Transient Infrastructure:** Attackers build temporary infrastructure ("burners") using short-lived cloud instances or automated server creation. If an IP gets flagged, it is destroyed, and traffic seamlessly migrates to a new host within minutes.

### Dimension D: Behavioral Stealth ("Living off the Land")

The stealthiest way to operate inside a target network is to **use the system's own built-in tools against it** (known as _Living off the Land_ or _LotL_).

```text
   TRADITIONAL ATTACK                       STEALTHY LotL ATTACK
  ┌──────────────────┐                     ┌──────────────────┐
  │ Download Custom  │ ◄── Flags EDR ───►  │ Use Built-in OS  │
  │ Port Scanner     │   & Network IDS     │ Tools (e.g., PowerShell,
  └────────┬─────────┘                     │  Netsh, WMI, SSH)│
           │                               └────────┬─────────┘
           ▼                                        ▼
   Alert Triggered!                         Blends into Admin Work
```

- **Passive Reconnaissance:** Instead of actively scanning ports (which generates inbound network noise), attackers listen passively to broadcast traffic (like ARP, LLMNR, or mDNS) or query directory services like Active Directory using legitimate domain accounts.
- **Native Administrative Tools:** Instead of dropping custom malware or third-party port scanners onto a host, attackers use native OS utilities—such as PowerShell, `netstat`, `ping`, or administrative scripts—which naturally run on corporate networks every day.

## 3. The Grand Trade-Off: Speed vs. Stealth vs. Completeness

In security engineering, stealth operates under an ironclad constraint often referred to as the **Security Reconnaissance Triad**:

```text
                       [ SPEED ]
                         /   \
                        /     \
                       /       \
                      /   YOU   \
                     /    CAN    \
                    /    CHOOSE   \
                   /       TWO     \
                  /                 \
         [ STEALTH ] ────────── [ COMPLETENESS ]
```

1. **Fast + Complete = Loud:** Running a full port and vulnerability scan across an entire enterprise subnetwork in minutes (e.g., Masscan). You get 100% visibility fast, but every security alarm in the building goes off.
2. **Stealthy + Complete = Painfully Slow:** Scanning every host and port, but spacing requests out over weeks and using proxy chains. You get full visibility silently, but it takes immense time and effort.
3. **Fast + Stealthy = Incomplete:** Checking only a couple of high-value ports on a few specific IP addresses using passive intelligence. You stay under the radar, but you miss potential hidden entry points.

## Summary

The textbook definition of "stealth" (like the TCP SYN scan) focused purely on **evading host application logs**.

Modern stealth focuses on **evading network-wide behavioral analytics**. It requires an operator to act slowly, use legitimate tools, mask infrastructure behind trusted cloud providers, and mimic the precise daily patterns of a normal employee or network administrator.

## Related Notes

- [[Firewall & IDS, IPS Evasion]]
- [[Nmap Cheatsheet]]
- [[Footprinting Cheatsheet]]
