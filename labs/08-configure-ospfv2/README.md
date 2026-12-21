# Single-Area OSPFv2 Configuration

Cisco Packet Tracer | CCNA 200-301

## Overview

Implement single-area OSPFv2 across six routers in point-to-point and broadcast multiaccess networks. Configure dynamic routing, designated router election, passive interfaces, default route propagation, reference bandwidth, interface cost, and OSPF timers.

The objective is to provide connectivity between all internal hosts and the simulated internet server.

## Topology

```mermaid
flowchart TD
    P1["P2P-1"] ---|"10.0.0.0/30"| P2["P2P-2"]
    P2 ---|"10.0.0.4/30"| P3["P2P-3"]
    P3 ---|"10.0.0.8/30"| P1
    P1 ---|"10.0.0.12/30"| B1["BC-1 · DR / ASBR"]
    B1 ---|"64.0.100.0/30"| ISP["ISP"] --- SERVER["Internet Server · 203.0.113.100"]
    B1 --- LAN["Broadcast segment · 10.0.1.0/29"]
    LAN --- B2["BC-2"]
    LAN --- B3["BC-3"]
    P2 --- A["PC 1 · 192.168.1.10"]
    P2 --- L["Laptop 1 · 192.168.2.20"]
    P3 --- W["Workgroup Server · 192.168.3.14"]
    B2 --- C["PC 2 · 192.168.4.40"]
    B3 --- D["PC 3 · 192.168.5.50"]
```

## Addressing

| Router | Interface | IPv4 address |
| --- | --- | --- |
| P2P-1 | S0/1/0 | 10.0.0.1/30 |
| P2P-1 | S0/1/1 | 10.0.0.9/30 |
| P2P-1 | S0/2/0 | 10.0.0.13/30 |
| P2P-2 | S0/1/0 | 10.0.0.2/30 |
| P2P-2 | S0/1/1 | 10.0.0.5/30 |
| P2P-2 | G0/0/0 | 192.168.1.1/24 |
| P2P-2 | G0/0/1 | 192.168.2.1/24 |
| P2P-3 | S0/1/0 | 10.0.0.6/30 |
| P2P-3 | S0/1/1 | 10.0.0.10/30 |
| P2P-3 | G0/0/0 | 192.168.3.1/28 |
| BC-1 | S0/1/0 | 10.0.0.14/30 |
| BC-1 | S0/1/1 | 64.0.100.2/30 |
| BC-1 | G0/0/0 | 10.0.1.1/29 |
| BC-2 | G0/0/0 | 192.168.4.1/24* |
| BC-2 | G0/0/1 | 10.0.1.2/29 |
| BC-3 | G0/0/0 | 192.168.5.1/24 |
| BC-3 | G0/0/1 | 10.0.1.3/29 |

| End device | IP address | Default gateway |
| --- | --- | --- |
| PC 1 | 192.168.1.10/24 | 192.168.1.1 |
| Laptop 1 | 192.168.2.20/24 | 192.168.2.1 |
| Workgroup Server | 192.168.3.14/28 | 192.168.3.1 |
| PC 2 | 192.168.4.40/24 | 192.168.4.1 |
| PC 3 | 192.168.5.50/24 | 192.168.5.1 |
| Internet Server | 203.0.113.100/24 | ISP-provided |

**Addressing note:** The original instructions list BC-2 G0/0/0 as 192.168.4.1/30, but PC 2 is 192.168.4.40/24. These are inconsistent. This README assumes the intended gateway prefix is /24. Verify the actual Packet Tracer configuration and correct the mismatch if necessary.

## OSPF design

| Parameter | Value |
| --- | --- |
| OSPF version | OSPFv2 |
| Process ID | 10 |
| Area | 0 |
| Reference bandwidth | 10,000 Mbps |
| Gigabit Ethernet cost | 10 |
| Fast Ethernet cost | 100 |
| P2P-1 S0/1/1 cost | 50 |
| BC-1 router ID | 6.6.6.6 |
| BC-2 router ID | 5.5.5.5 |
| BC-3 router ID | 4.4.4.4 |
| BC-1 broadcast interface priority | 255 |
| P2P-1 to BC-1 hello/dead interval | 20 / 80 seconds |

Headquarters routers (P2P-1, P2P-2, P2P-3) use OSPF network statements. Data Service routers (BC-1, BC-2, BC-3) activate OSPF directly on the participating interfaces.

## Configuration

The following commands assume the router interfaces are already addressed and enabled. Enter privileged EXEC and global configuration mode before applying each router's configuration.

### P2P-1

```text
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
exit
interface Serial0/1/1
 ip ospf cost 50
exit
interface Serial0/2/0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
```

### P2P-2

```text
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 passive-interface GigabitEthernet0/0/0
 passive-interface GigabitEthernet0/0/1
```

### P2P-3

```text
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.15 area 0
 passive-interface GigabitEthernet0/0/0
```

### BC-1

```text
router ospf 10
 router-id 6.6.6.6
 auto-cost reference-bandwidth 10000
exit
interface GigabitEthernet0/0/0
 ip ospf priority 255
 ip ospf 10 area 0
exit
interface Serial0/1/0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
 ip ospf 10 area 0
exit
ip route 0.0.0.0 0.0.0.0 Serial0/1/1
router ospf 10
 default-information originate
```

Do not enable OSPF on the ISP-facing S0/1/1 interface. The static default route is advertised into OSPF by BC-1.

### BC-2

```text
router ospf 10
 router-id 5.5.5.5
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/0/0
exit
interface GigabitEthernet0/0/0
 ip ospf 10 area 0
exit
interface GigabitEthernet0/0/1
 ip ospf 10 area 0
```

### BC-3

```text
router ospf 10
 router-id 4.4.4.4
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/0/0
exit
interface GigabitEthernet0/0/0
 ip ospf 10 area 0
exit
interface GigabitEthernet0/0/1
 ip ospf 10 area 0
```

Passive interfaces advertise connected LAN prefixes without forming OSPF adjacencies with end devices.

### Designated router election

BC-1 has the highest priority (255) and is intended to become the DR. Configure its priority before neighbors elect a DR. OSPF election is non-preemptive: changing the priority after an election does not immediately replace the existing DR. If necessary, restart the OSPF election in the lab and verify the resulting roles.

## Verification

### OSPF neighbor relationships and routing

Run on all routers:

```text
show ip ospf neighbor
show ip route ospf
show ip protocols
show ip ospf interface brief
```

### DR election and default route

Run on BC-1:

```text
show ip ospf interface g0/0/0
show ip route
```

Expected: BC-1 is DR on the broadcast segment and has a static default route. Other OSPF routers should learn an external default route (typically marked O*E2).

### Interface cost and timers

Run on P2P-1:

```text
show ip ospf interface s0/1/1
show ip ospf interface s0/2/0
```

Run on BC-1:

```text
show ip ospf interface s0/1/0
```

Expected: P2P-1 S0/1/1 cost is 50, while both ends of the P2P-1–BC-1 link report hello 20 seconds and dead 80 seconds.

### End-to-end connectivity

Run from each internal host:

```text
ping 203.0.113.100
```

| Source | Destination | Expected | Observed |
| --- | --- | --- | --- |
| PC 1 | Internet Server | Success | Not recorded |
| Laptop 1 | Internet Server | Success | Not recorded |
| Workgroup Server | Internet Server | Success | Not recorded |
| PC 2 | Internet Server | Success | Not recorded |
| PC 3 | Internet Server | Success | Not recorded |

Successful internet-server pings also require the ISP to have working return routing, as assumed in the lab. The screenshot below records BC-1's OSPF and routing output; end-to-end ping results remain unrecorded.

## Skills demonstrated

- Single-area OSPFv2 dynamic routing
- Network statements and wildcard masks
- Interface-based OSPF activation
- Point-to-point and broadcast multiaccess networks
- Router ID and DR/BDR election
- Passive interface configuration
- Default route origination
- Reference bandwidth and manual interface cost
- Hello/dead interval tuning
- Neighbor, routing table, and connectivity verification

## Result screenshots

BC-1 shows FULL neighbor relationships with P2P-1, BC-2 and BC-3, and its broadcast interface is the DR. The routing table includes OSPF-learned internal networks and the static default route toward the ISP.

![BC-1 OSPF neighbors, designated router role and routing table](08.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
