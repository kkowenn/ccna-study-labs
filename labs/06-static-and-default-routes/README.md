# Configure IPv4 and IPv6 Static and Default Routes

Cisco Packet Tracer | CCNA 200-301

## Overview

Implement dual-stack static routing across a network connected to two ISP routers. Configure primary and floating static routes for IPv4 and IPv6, including default routes, internal LAN routes, and customer-server host routes. Test whether backup routes provide connectivity when the primary WAN link fails.

## Topology

```mermaid
flowchart TD
    A["PC-A · LAN 1"] --- EDGE["Edge_Router"]
    B["PC-B · LAN 2"] --- EDGE
    EDGE ---|"Primary · S0/0/0 · 10.10.10.0/30"| ISP1["ISP1"]
    EDGE ---|"Backup · S0/0/1 · 10.10.10.4/30"| ISP2["ISP2"]
    ISP1 --- NET["Shared network · 198.0.0.0/24"]
    ISP2 --- NET
    NET --- SERVER["Customer Server · 198.0.0.10<br/>2001:db8:f:f::10"]
```

## Addressing

| Device | Interface | IPv4 address | IPv6 address |
| --- | --- | --- | --- |
| Edge_Router | S0/0/0 | 10.10.10.2/30 | 2001:db8:a:1::2/64 |
| Edge_Router | S0/0/1 | 10.10.10.6/30 | 2001:db8:a:2::2/64 |
| Edge_Router | G0/0 | 192.168.10.17/28 | 2001:db8:1:10::1/64 |
| Edge_Router | G0/1 | 192.168.11.33/27 | 2001:db8:1:11::1/64 |
| ISP1 | S0/0/0 | 10.10.10.1/30 | 2001:db8:a:1::1/64 |
| ISP1 | G0/0 | 198.0.0.1/24 | 2001:db8:f:f::1/64 |
| ISP2 | S0/0/1 | 10.10.10.5/30 | 2001:db8:a:2::1/64 |
| ISP2 | G0/0 | 198.0.0.2/24 | 2001:db8:f:f::2/64 |
| PC-A | NIC | 192.168.10.19/28 | 2001:db8:1:10::19/64 |
| PC-B | NIC | 192.168.11.4/27* | 2001:db8:1:11::45 |
| Customer Server | NIC | 198.0.0.10 | 2001:db8:f:f::10 |

### Internal network prefixes

| Network | IPv4 prefix | IPv6 prefix | IPv4 gateway |
| --- | --- | --- | --- |
| LAN 1 | 192.168.10.16/28 | 2001:db8:1:10::/64 | 192.168.10.17 |
| LAN 2 | 192.168.11.32/27 | 2001:db8:1:11::/64 | 192.168.11.33 |

**Addressing note:** The supplied PC-B IPv4 address (192.168.11.4/27) is outside LAN 2's subnet (192.168.11.32/27). Verify the actual activity file. If the supplied address is present, correct it to an unused address within the LAN 2 subnet, such as 192.168.11.45/27, with gateway 192.168.11.33, subject to the activity's required addressing. PC-B and the server's omitted IPv6 prefix lengths should be verified against their respective /64 LANs.

## Routing design

| Route type | IPv4 | IPv6 |
| --- | --- | --- |
| Default | 0.0.0.0/0 | ::/0 |
| Host | 198.0.0.10/32 | 2001:db8:f:f::10/128 |
| Primary WAN | ISP1, AD 1 | ISP1, AD 1 |
| Floating WAN | ISP2, AD 5 | ISP2, AD 5 |

A floating static route uses a higher administrative distance than the primary route to the same destination. It becomes the preferred route when the primary route is removed from the routing table. A more specific host route takes precedence over a default route by longest-prefix matching.

## 1. Edge_Router — Default routes

Enter global configuration mode before applying the following commands. IPv6 forwarding must be enabled on participating routers.

### IPv4 — Exit-interface default routes

```text
ip route 0.0.0.0 0.0.0.0 Serial0/0/0
ip route 0.0.0.0 0.0.0.0 Serial0/0/1 5
```

### IPv6 — Next-hop default routes

```text
ipv6 unicast-routing
ipv6 route ::/0 2001:db8:a:1::1
ipv6 route ::/0 2001:db8:a:2::1 5
```

## 2. ISP1 — Routes to internal LANs

### IPv4 — Primary next-hop routes

```text
ip route 192.168.10.16 255.255.255.240 10.10.10.2
ip route 192.168.11.32 255.255.255.224 10.10.10.2
```

### IPv4 — Floating exit-interface routes

```text
ip route 192.168.10.16 255.255.255.240 GigabitEthernet0/0 5
ip route 192.168.11.32 255.255.255.224 GigabitEthernet0/0 5
```

These interface-only routes follow the lab requirement. On a shared Ethernet network, forwarding to remote IPv4 destinations using only an exit interface may depend on proxy ARP. In production, a specific next hop (198.0.0.2) or a fully specified static route is generally preferable.

### IPv6 — Primary next-hop and floating routes

```text
ipv6 unicast-routing
ipv6 route 2001:db8:1:10::/64 2001:db8:a:1::2
ipv6 route 2001:db8:1:11::/64 2001:db8:a:1::2
ipv6 route 2001:db8:1:10::/64 2001:db8:f:f::2 5
ipv6 route 2001:db8:1:11::/64 2001:db8:f:f::2 5
```

### ISP2 — Return-path prerequisite

The instructions do not explicitly require configuring ISP2. For end-to-end failover, verify that ISP2 already has routes to both internal LANs via Edge_Router. If absent and permitted by the activity, the following routes provide the required return path:

```text
ip route 192.168.10.16 255.255.255.240 10.10.10.6
ip route 192.168.11.32 255.255.255.224 10.10.10.6
ipv6 unicast-routing
ipv6 route 2001:db8:1:10::/64 2001:db8:a:2::2
ipv6 route 2001:db8:1:11::/64 2001:db8:a:2::2
```

## 3. Edge_Router — Customer-server host routes

### IPv4 — Exit-interface host routes

```text
ip route 198.0.0.10 255.255.255.255 Serial0/0/0
ip route 198.0.0.10 255.255.255.255 Serial0/0/1 5
```

### IPv6 — Primary next-hop and floating exit-interface host routes

```text
ipv6 route 2001:db8:f:f::10/128 2001:db8:a:1::1
ipv6 route 2001:db8:f:f::10/128 Serial0/0/1 5
```

## 4. Verification

### Router interfaces and routing tables

Run on all routers:

```text
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
```

On Edge_Router, verify that both primary and backup routes are configured:

```text
show running-config | include ip route
show running-config | include ipv6 route
```

Expected: the active routes use ISP1 with administrative distance 1. The backup routes remain configured with administrative distance 5, but normally do not appear as active routes to the same prefix.

### Baseline connectivity

Run on PC-A and PC-B:

```text
ping 198.0.0.10
ping 2001:db8:f:f::10
tracert 198.0.0.10
tracert 2001:db8:f:f::10
```

### Failover test

In the Packet Tracer lab, temporarily disable the primary WAN interface on Edge_Router:

```text
configure terminal
interface Serial0/0/0
 shutdown
end
show ip route
show ipv6 route
```

Repeat the ping and traceroute tests from both PCs. Verify that the floating routes via ISP2 become active with AD 5 and that return traffic can reach the internal LANs.

### Restore the primary WAN

```text
configure terminal
interface Serial0/0/0
 no shutdown
end
show ip route
show ipv6 route
```

Expected: when the link and its routes recover, the primary routes with the lower administrative distance become active again.

## Test results

| Test | Expected | Observed |
| --- | --- | --- |
| PC-A IPv4 ping to customer server | Success via ISP1 | Not recorded |
| PC-A IPv6 ping to customer server | Success via ISP1 | Not recorded |
| PC-B IPv4 ping to customer server | Success via ISP1 after addressing is verified | Not recorded |
| PC-B IPv6 ping to customer server | Success via ISP1 | Not recorded |
| IPv4 ping after ISP1 link shutdown | Success via ISP2 | Not recorded |
| IPv6 ping after ISP1 link shutdown | Success via ISP2 | Not recorded |
| Primary link recovery | Routes return to ISP1 | Not recorded |

The screenshot below records Edge_Router's routing tables and static route configuration. Ping and failover results remain unrecorded. All expected results assume correct addressing, active interfaces, and functional return routing.

**Limitation:** Floating static routes provide backup when the primary route becomes invalid. They do not inherently detect remote service failures while the local WAN remains up. Production designs may use route tracking or dynamic routing for additional failure detection.

## Skills demonstrated

- IPv4 and IPv6 dual-stack routing
- Static, default, floating static and host routes
- Subnet masks and IPv6 prefix lengths
- Administrative distance and longest-prefix matching
- Next-hop and exit-interface route configuration
- Redundant WAN routing and failover testing
- Forward and return-path troubleshooting

## Result screenshots

Edge_Router's IPv4 and IPv6 routing tables show the active primary routes. The configuration output also lists the backup routes with administrative distance 5. The recorded configuration uses next-hop addresses for the IPv4 default routes and the backup IPv6 host route.

![Edge_Router IPv4 and IPv6 routing tables and primary and backup static routes](06.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
