# Modify Single-Area OSPFv2

Cisco Packet Tracer | CCNA 200-301

## Overview

Modify an existing OSPFv2 network by tuning neighbor hello/dead intervals and manipulating the routing metric through interface bandwidth. Diagnose an adjacency failure caused by mismatched timers, restore the adjacency, and verify the resulting change in forwarding paths.

## Topology

```mermaid
flowchart TD
    PC1["PC1 · 172.16.1.2"] --- R1["R1"]
    PC2["PC2 · 172.16.2.2"] --- R2["R2"]
    PC3["PC3 · 192.168.1.2"] --- R3["R3"]
    R1 ---|"172.16.3.0/30"| R2
    R1 ---|"192.168.10.4/30"| R3
    R3 ---|"192.168.10.8/30"| R2
    R2 ---|"209.165.200.224/27"| ISP["ISP"]
    ISP --- SERVER["Web Server · 64.100.1.2"]
```

## Addressing

| Router | Interface | IPv4 address |
| --- | --- | --- |
| R1 | G0/0 | 172.16.1.1/24 |
| R1 | S0/0/0 | 172.16.3.1/30 |
| R1 | S0/0/1 | 192.168.10.5/30 |
| R2 | G0/0 | 172.16.2.1/24 |
| R2 | S0/0/0 | 172.16.3.2/30 |
| R2 | S0/0/1 | 192.168.10.9/30 |
| R2 | S0/1/0 | 209.165.200.225/27 |
| R3 | G0/0 | 192.168.1.1/24 |
| R3 | S0/0/0 | 192.168.10.6/30 |
| R3 | S0/0/1 | 192.168.10.10/30 |

| End device | IPv4 address | Default gateway |
| --- | --- | --- |
| PC1 | 172.16.1.2/24 | 172.16.1.1 |
| PC2 | 172.16.2.2/24 | 172.16.2.1 |
| PC3 | 192.168.1.2/24 | 192.168.1.1 |
| Web Server | 64.100.1.2/24 | 64.100.1.1 |

## Configuration objectives

| Parameter | Target |
| --- | --- |
| OSPF process | Existing process 1 |
| R1–R2 hello interval | 15 seconds |
| R1–R2 dead interval | 60 seconds |
| R1 S0/0/0 configured bandwidth | 64 kbps |
| Initial preferred path | R1 → R2 → ISP |
| Expected modified path | R1 → R3 → R2 → ISP |

OSPF and basic IP connectivity are preconfigured. No new OSPF process is required.

## 1. Baseline connectivity

From PC1:

```text
ping 172.16.2.2
ping 192.168.1.2
ping 64.100.1.2
tracert 64.100.1.2
```

Verify connectivity from PC2 and PC3 as well. On R1 and R2, use the following commands to establish the initial adjacency and timer settings:

```text
show ip ospf neighbor
show ip ospf interface s0/0/0
show ip route
```

## 2. Modify OSPF hello and dead timers

### R1

```text
configure terminal
interface Serial0/0/0
 ip ospf hello-interval 15
 ip ospf dead-interval 60
end
```

The R1–R2 adjacency is expected to fail once the previous neighbor timeout expires because the timers no longer match. Inspect the adjacency state with:

```text
show ip ospf neighbor
show ip ospf interface s0/0/0
```

### R2 — Restore the adjacency

```text
configure terminal
interface Serial0/0/0
 ip ospf hello-interval 15
 ip ospf dead-interval 60
end
```

The neighbor relationship should return to FULL after the timers agree and the routers synchronize their link-state databases.

## 3. Modify the OSPF path cost

From PC1, record the path to the web server before changing bandwidth:

```text
tracert 64.100.1.2
```

### R1

```text
configure terminal
interface Serial0/0/0
 bandwidth 64
end
```

OSPF calculates interface cost from the reference bandwidth divided by the configured interface bandwidth, unless the cost is explicitly overridden. With the default 100 Mbps reference bandwidth, 64 kbps produces an OSPF cost of 1562.

The bandwidth command changes the interface's logical bandwidth value used by routing calculations; it does not change the physical serial link speed. Increasing the cost of the R1-to-R2 direction should make R1 prefer the alternate path through R3, assuming the other OSPF costs remain at their initial lab values.

## 4. Verify routing behavior

### R1 and R2 — Neighbor and timer verification

```text
show ip ospf neighbor
show ip ospf interface s0/0/0
```

Expected:

- R1 and R2 are neighbors in the FULL state.
- Hello interval is 15 seconds.
- Dead interval is 60 seconds.

### R1 — Interface cost and routing verification

```text
show interfaces s0/0/0
show ip ospf interface s0/0/0
show ip route
show ip route ospf
```

Expected:

- Configured bandwidth is 64 Kbit/sec.
- Direct R1-to-R2 link has an increased OSPF cost.
- The selected route toward the web server uses the lower-cost alternative via R3.

### PC1 — Compare the forwarding paths

```text
tracert 64.100.1.2
```

| Stage | Expected router path |
| --- | --- |
| Before bandwidth adjustment | R1 → R2 → ISP → Web Server |
| After bandwidth adjustment | R1 → R3 → R2 → ISP → Web Server |

The original activity provides example traceroute output for both paths. Exact displayed hop addresses can vary with the interfaces used to source ICMP responses.

## 5. End-to-end connectivity tests

| Source | Destination | Expected | Observed |
| --- | --- | --- | --- |
| PC1 | PC2 | Success | Not recorded |
| PC1 | PC3 | Success | Not recorded |
| PC2 | PC3 | Success | Not recorded |
| PC1 | Web Server | Success | Not recorded |
| PC2 | Web Server | Success | Not recorded |
| PC3 | Web Server | Success | Not recorded |

Test using each PC's command prompt. End-to-end connectivity results remain unrecorded. The screenshot below records R1's neighbor states, modified timers and cost, and selected routes.

## Skills demonstrated

- OSPFv2 adjacency troubleshooting
- Hello and dead timer configuration
- Neighbor state and link-state synchronization verification
- OSPF metric and interface bandwidth tuning
- Route reconvergence and alternate path selection
- Routing-table inspection
- ICMP and traceroute connectivity testing

## Result screenshots

R1 has two FULL OSPF neighbors. Its S0/0/0 interface reports hello/dead intervals of 15/60 seconds and cost 1562. The default route uses 192.168.10.6, the next hop through R3.

![R1 OSPF neighbors, modified interface timers and cost, and routing table](07.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
