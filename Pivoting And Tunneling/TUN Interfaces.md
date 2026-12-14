---
module: Pivoting And Tunneling
category: methodology
os: [linux, windows]
tags:
  - cpts
  - pivoting
  - tunneling
  - tun
  - networking
  - vpn
---

# TUN Interfaces

A **TUN (Network TUNnel) interface** is a virtual **Layer 3 (IP)** network interface created by the operating system. Instead of sending packets to a physical network card, applications write IP packets to the TUN interface, where they can be captured, encrypted, and forwarded through a tunnel to a remote system.

TUN interfaces are commonly used by VPNs and tunneling tools such as **[[Ligolo-ng]]**, **WireGuard**, and **OpenVPN**.

---

## How It Works

1. An application sends an IP packet.
2. The operating system routes the packet to the TUN interface.
3. The tunneling application reads the packet from the interface.
4. The packet is encapsulated and sent through the tunnel.
5. The remote endpoint decapsulates the packet and forwards it to its destination.

The return traffic follows the same process in reverse.

---

## Traffic Flow

```text
Application
      │
      ▼
Operating System
      │
Routing Table
      │
      ▼
TUN Interface
      │
      ▼
Tunnel Application
      │
Encrypted Tunnel
      │
      ▼
Remote Endpoint
      │
      ▼
Destination Host
```

---

## TUN vs Physical Network Interface

| Physical Interface                        | TUN Interface                                      |
| ----------------------------------------- | -------------------------------------------------- |
| Connected to a physical network card      | Virtual interface created by software              |
| Sends packets over Ethernet or Wi-Fi      | Sends packets through a software tunnel            |
| Communicates directly with local networks | Communicates with remote networks through a tunnel |
| Requires physical hardware                | Exists entirely in software                        |

---

## TUN vs SOCKS Proxy

| TUN Interface                             | SOCKS Proxy                                          |
| ----------------------------------------- | ---------------------------------------------------- |
| Operates at Layer 3 (IP)                  | Operates at the application layer                    |
| Routes IP packets                         | Proxies individual application connections           |
| Transparent to applications               | Applications must support SOCKS or use `proxychains` |
| Uses the operating system's routing table | Uses proxy configuration                             |

Because a TUN interface integrates with the operating system's networking stack, most tools work without modification. Once routes are configured, applications simply send traffic as they normally would.

---

## Common Use Cases

- VPNs (WireGuard, OpenVPN)
- Network pivoting during penetration tests
- Routing traffic into isolated networks
- Accessing internal subnets through compromised hosts

---

## Key Points

- A TUN interface is a **virtual Layer 3 network adapter**.
- It carries **IP packets**, not Ethernet frames.
- Traffic is directed to the interface through the operating system's routing table.
- Tunnel software reads packets from the interface, transports them to a remote endpoint, and injects the responses back into the operating system.
- Tools interact with a TUN interface as if it were a normal network adapter.

## See Also

- [[Ligolo-ng]] — Pivoting tool that uses a TUN interface for Layer 3 routing.
- [[Ligolo-ng + Metasploit Internal Pivot Guide]] — Practical workflow using a Ligolo TUN interface.
- [[Chisel]] — SOCKS-based tunneling alternative (application-layer proxying).
