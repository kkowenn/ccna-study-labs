# Lab 09 — Configure and Modify Standard IPv4 ACLs

Cisco Packet Tracer | CCNA 200-301

## Overview

Implement source-based IPv4 traffic filtering between two branch locations. Use numbered and named standard ACLs, apply them outbound close to their destination LANs, and modify an existing policy in place to permit traffic from a simulated external network.

## Topology

```mermaid
flowchart LR
    A["PC-A · 192.168.10.3"] --- S1["S1"] --- R1["R1"]
    B["PC-B · 192.168.20.3"] --- S2["S2"] --- R1
    R1 ---|"10.1.1.0/30"| EDGE["Edge · ISP"]
    EDGE ---|"10.2.2.0/30"| R3["R3"]
    R3 --- S3["S3"] --- C["PC-C · 192.168.30.3"]
    R3 --- S4["S4"] --- D["PC-D · 192.168.40.3"]
    EDGE ---|"209.165.200.224/27"| EXT["External server · 209.165.200.254"]
```

## Addressing

| LAN | Gateway | Client |
| --- | --- | --- |
| 192.168.10.0/24 | R1 G0/0/0 — 192.168.10.1 | PC-A |
| 192.168.20.0/24 | R1 G0/0/1 — 192.168.20.1 | PC-B |
| 192.168.30.0/24 | R3 G0/0/0 — 192.168.30.1 | PC-C |
| 192.168.40.0/24 | R3 G0/0/1 — 192.168.40.1 | PC-D |

## Access policy

| Destination LAN | Permitted sources | Other sources |
| --- | --- | --- |
| 192.168.30.0/24 | 192.168.10.0/24, 192.168.20.0/24 | Deny |
| 192.168.10.0/24 | PC-C (192.168.30.3), 192.168.40.0/24, 209.165.200.224/27 | Deny |

Standard ACLs match source IPv4 addresses, not ports or destination addresses. Applying each ACL outbound on the destination LAN's router interface limits its effect to traffic routed toward that LAN. The ISP Edge router is not modified.

## R3 configuration

```text
access-list 1 remark Allow R1 LANs Access
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 deny any
interface GigabitEthernet0/0/0
 ip access-group 1 out
```

## R1 configuration

Final expected policy after modification:

```text
ip access-list standard BRANCH-OFFICE-POLICY
 10 permit host 192.168.30.3
 20 permit 192.168.40.0 0.0.0.255
 30 permit 209.165.200.224 0.0.0.31
 40 deny any
exit
interface GigabitEthernet0/0/0
 ip access-group BRANCH-OFFICE-POLICY out
```

The new entries permit packets sourced from the external subnet and add an explicit default deny. This is source-based filtering, not stateful inspection; it also permits unsolicited traffic from that subnet toward the destination LAN.

## Verification

Run on R1 and R3:

```text
show access-lists
show ip interface brief
show ip interface g0/0/0
show running-config | include access-group
```

### Expected test outcomes

| Test | Expected after final policy |
| --- | --- |
| PC-A ping PC-C | Permit |
| PC-B ping PC-C | Permit |
| PC-D ping PC-C | Deny |
| PC-C ping PC-A | Permit |
| R3 extended ping sourced from 192.168.30.1 to PC-A | Deny |
| PC-D ping PC-A | Permit |
| PC-A ping external server 209.165.200.254 | Permit |

The tests assume baseline routing and endpoint connectivity are functioning. In particular, both request and reply packets must be allowed by the applicable ACLs.

The table lists expected results based on the lab instructions. The screenshots below record the configured ACLs, selected ping tests and R3's ACL match counters.

## Skills demonstrated

- Standard numbered and named IPv4 ACLs
- Source-address filtering and wildcard masks
- Outbound ACL placement near the destination
- Explicit deny rules and match counters
- Named ACL modification using sequence numbers
- Connectivity testing and policy troubleshooting

## Result screenshots

### R1 — Named ACL and interface assignment

R1's BRANCH-OFFICE-POLICY contains the permitted sources and explicit deny rule. The interface output confirms that the ACL is applied outbound on G0/0/0.

![R1 named standard ACL and outbound assignment on G0/0/0](R3.png)

### R3 — Numbered ACL and interface assignment

R3's ACL 1 permits the two R1 LANs and denies other sources. It is applied outbound on G0/0/0 toward PC-C's LAN.

![R3 numbered standard ACL and outbound assignment on G0/0/0](R1.png)

### PC-A — Permitted destinations

PC-A receives three of four replies from both PC-C and the external server. Each test has one initial timeout and reports 25% packet loss.

![PC-A ping results to PC-C and the external server](pcD.png)

### PC-D — Permitted and denied destinations

PC-D receives all four replies from PC-A. Its ping to PC-C receives destination-unreachable messages and reports 100% packet loss.

![PC-D successful ping to PC-A and blocked ping to PC-C](pcA.png)

### R3 — ACL match counters

ACL 1 records four matches for the permit rule covering 192.168.10.0/24 and four matches for the explicit deny rule.

![R3 outbound ACL assignment and permit and deny match counters](result.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
