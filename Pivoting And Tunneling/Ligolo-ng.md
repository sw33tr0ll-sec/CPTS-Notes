---
module: Pivoting And Tunneling
category: tool
os: [linux]
tags:
  - cpts
  - pivoting
  - tunneling
  - ligolo-ng
  - tun
  - routing
---

# Ligolo-ng

[Ligolo-ng](https://github.com/nicocha30/ligolo-ng) is a tunnelling and pivoting tool that provides Layer 3 (IP) connectivity through compromised hosts, allowing an attacker to access remote networks reachable from those hosts.

Instead of exposing a SOCKS proxy, Ligolo-ng creates virtual network links using [[TUN Interfaces]], allowing the attacker to route traffic directly into remote networks.

This makes remote subnets appear as locally connected networks, enabling most networking tools to work without proxy configuration.

---

## Components

### Proxy

The **proxy** runs on the attacker's machine and accepts incoming connections from agents. It is responsible for managing sessions and transporting traffic between TUN interfaces and connected agents.

### Agent

The **agent** runs on a compromised host and establishes an outbound TLS connection to the proxy. Once a tunnel is established, the agent receives packets from the proxy, processes them through gVisor's user-space network stack, and performs network operations from the compromised host's network context.

In multi-hop pivoting scenarios, additional agents can be deployed on hosts reachable through existing pivots, extending access into deeper networks.

---

## How It Works

1. The attacker starts the Ligolo-ng proxy.
2. The compromised host runs the Ligolo-ng agent.
3. The agent establishes an outbound TLS connection to the proxy.
4. A TUN interface is created on the attacker's machine and associated with the Ligolo-ng tunnel.
5. Routes are added for the target's internal subnets.
6. Traffic sent to the TUN interface is forwarded through the tunnel and exits from the compromised host onto the internal network.

---

## Architecture

```mermaid
graph TD

    subgraph A["Attacker"]
        Tools["Nmap / SMB / RDP"]
        Routes["Routing Table"]
        Tun["TUN Interface"]
        Proxy["Ligolo-ng Proxy"]
    end

    subgraph P["Pivot Host"]
        Agent["Ligolo-ng Agent"]
        Network["Reachable Internal Networks"]
    end

    Tools --> Routes
    Routes --> Tun
    Tun --> Proxy

    Proxy <-->|TLS Tunnel| Agent
    Agent --> Network
```

---

## Multi-Hop Pivoting

Ligolo-ng supports chaining multiple compromised hosts together to reach networks that are not directly accessible from the initial pivot.

```mermaid
graph TD

    Attacker[Attacker Machine]
    Tun[TUN Interface]
    Proxy[Ligolo-ng Proxy]

    Agent1[Ligolo-ng Agent 1]
    NetA[Network A]

    Agent2[Ligolo-ng Agent 2]
    NetB[Network B]

    Agent3[Ligolo-ng Agent 3]
    NetC[Network C]

    Attacker --> Tun
    Tun --> Proxy

    Proxy <-->|TLS Tunnel| Agent1
    Agent1 --> NetA

    NetA --> Agent2
    Agent2 --> NetB

    NetB --> Agent3
    Agent3 --> NetC
```

Each additional pivot extends the attacker's routing table, allowing traffic to traverse multiple internal networks transparently.

---

## Advantages

- Layer 3 pivoting through a TUN interface.
- No `proxychains` required.
- Native support for routing multiple internal subnets.
- TLS-encrypted communication.
- Supports chained pivots for deep network traversal.

---

## Verification

- Confirm the agent session is visible in the proxy console (`session`).
- Confirm the tunnel is active after `tunnel_start`.
- Confirm routes point to the Ligolo interface on the attacker machine (`ip route`).
- Test reachability to an internal target (for example, `nc -zv <TARGET_IP> <PORT>`).

## Cleanup

- Stop listeners and the tunnel in the proxy console when finished (`listener_list`, `listener_stop <ID>`, `tunnel_stop`).
- Remove temporary routes from the attacker machine (for example, `sudo ip route del <INTERNAL_SUBNET_CIDR> dev ligolo`).
- Stop the agent on the pivot host.

## See Also

- [[Ligolo-ng + Metasploit Internal Pivot Guide]] — Full workflow for routing and Metasploit reverse-shell relay.
- [[Chisel]] — HTTP/HTTPS SOCKS5 tunneling alternative when Layer 3 routing is not needed.
- [[TUN Interfaces]] — Background on the virtual interface Ligolo-ng uses.

## Key Points

- Ligolo-ng performs **network-layer (Layer 3) pivoting**, not application-layer proxying.
- Traffic is routed through virtual network interfaces instead of a SOCKS proxy.
- The agent establishes outbound TLS connections to the proxy, making Ligolo-ng useful in environments where inbound connections to compromised hosts are restricted, provided outbound connectivity to the proxy is allowed.
- Additional agents can be chained together to pivot through multiple internal networks.
