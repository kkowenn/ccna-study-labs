# Lab 11 — Extended IPv4 ACLs: Scenario 2

Cisco Packet Tracer | CCNA 200-301

## Overview

Apply host-specific IPv4 extended ACL rules to traffic leaving an internal LAN. Different clients are restricted from accessing selected services on two external hosts, while other IP traffic is explicitly permitted. OSPF provides reachability to remote networks.

## Topology

```mermaid
flowchart LR
    PC1["PC1 · 172.31.1.101"] --- SW1["SW1"]
    PC2["PC2 · 172.31.1.102"] --- SW1
    PC3["PC3 · 172.31.1.103"] --- SW1
    SW1 ---|"LAN · 172.31.1.96/27"| RT1["RT1 · 172.31.1.126"]
    RT1 ---|"WAN · 209.165.1.0/30"| WAN["Simulated external network"]
    WAN --- S1["64.101.255.254"]
    WAN --- S2["64.103.255.254"]
```

## Addressing and policy

| Item | Address |
| --- | --- |
| Internal LAN | 172.31.1.96/27 |
| RT1 G0/0 | 172.31.1.126/27 |
| RT1 S0/0/0 | 209.165.1.2/30 |
| OSPF neighbor | 209.165.1.1 |
| External hosts | 64.101.255.254, 64.103.255.254 |

| Source host | HTTP/HTTPS to external hosts | FTP to external hosts | ICMP to external hosts |
| --- | --- | --- | --- |
| 172.31.1.101 | Deny | Permit | Permit |
| 172.31.1.102 | Permit | Deny | Permit |
| 172.31.1.103 | Permit | Permit | Deny |

The policy matches the two specified external hosts only. Other unmatched IP traffic is permitted by the final ACL rule.

## RT1 configuration

Relevant configuration:

```text
ip access-list extended ACL
 deny tcp host 172.31.1.101 host 64.101.255.254 eq www
 deny tcp host 172.31.1.101 host 64.101.255.254 eq 443
 deny tcp host 172.31.1.101 host 64.103.255.254 eq www
 deny tcp host 172.31.1.101 host 64.103.255.254 eq 443
 deny tcp host 172.31.1.102 host 64.101.255.254 eq ftp
 deny tcp host 172.31.1.102 host 64.103.255.254 eq ftp
 deny icmp host 172.31.1.103 host 64.101.255.254
 deny icmp host 172.31.1.103 host 64.103.255.254
 permit ip any any
exit
interface GigabitEthernet0/0
 ip access-group ACL in
exit
router ospf 1
 network 172.31.1.96 0.0.0.31 area 0
 network 209.165.1.0 0.0.0.3 area 0
```

## Verification

Run on RT1:

```text
show access-lists
show ip interface brief
show ip ospf neighbor
show ip route
show ip interface g0/0
```

Observed results:

- G0/0 and S0/0/0 are up/up.
- Extended ACL is applied inbound on G0/0.
- OSPF neighbor 209.165.1.1 is in FULL state.
- Remote networks 64.100.0.0/15 and 64.102.0.0/15 appear as OSPF-learned routes.

### End-to-end test cases

The following are expected outcomes from the configured rules; service-level testing and ACL hit counters were not recorded.

| Test to either external host | Expected |
| --- | --- |
| PC1 HTTP/HTTPS | Deny |
| PC2 FTP | Deny |
| PC3 ICMP | Deny |
| PC1 ICMP | Permit |

## Skills demonstrated

- Host-specific filtering by source, destination, protocol and port
- Extended named ACLs and rule ordering
- Default-allow ACL policy with explicit deny rules
- Single-area OSPFv2 and neighbor verification
- Routing table analysis

## Result screenshots

RT1's output shows the host-specific ACL rules, its LAN and WAN interfaces up/up, a FULL OSPF neighbor at 209.165.1.1, and the learned routes to the external networks.

![RT1 extended ACL rules, interface status, OSPF neighbor and remote routes](11.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
