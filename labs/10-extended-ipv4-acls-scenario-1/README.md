# Lab 10 — Extended IPv4 ACLs: Scenario 1

Cisco Packet Tracer | CCNA 200-301

## Overview

Segment a network into three IPv4 subnets and use numbered and named extended access control lists (ACLs) to restrict access to an internal server. The policy permits only the required services and relies on implicit deny for other routed traffic from the two client LANs.

## Topology

```mermaid
flowchart TD
    PC1["PC1 · 172.22.34.66/27"] --- S1["S1"]
    S1 ---|"G0/0 · 172.22.34.65/27"| R1["R1"]
    PC2["PC2 · 172.22.34.98/28"] --- S2["S2"]
    S2 ---|"G0/1 · 172.22.34.97/28"| R1
    R1 ---|"G0/2 · 172.22.34.1/26"| S3["S3"]
    S3 --- SERVER["Server · 172.22.34.62/26"]
```

## Addressing

| Network | CIDR | Gateway | Wildcard |
| --- | --- | --- | --- |
| Server LAN | 172.22.34.0/26 | 172.22.34.1 | 0.0.0.63 |
| PC1 LAN | 172.22.34.64/27 | 172.22.34.65 | 0.0.0.31 |
| PC2 LAN | 172.22.34.96/28 | 172.22.34.97 | 0.0.0.15 |

## Access policy

| Source | FTP to server (TCP 21) | HTTP to server (TCP 80) | ICMP to server | Ping other client LAN |
| --- | --- | --- | --- | --- |
| PC1 LAN | Permit | Deny | Permit | Deny |
| PC2 LAN | Deny | Permit | Permit | Deny |

Other unmatched traffic entering the client-facing interfaces is implicitly denied.

## R1 configuration

Relevant ACL configuration:

```text
access-list 100 permit tcp 172.22.34.64 0.0.0.31 host 172.22.34.62 eq ftp
access-list 100 permit icmp 172.22.34.64 0.0.0.31 host 172.22.34.62
ip access-list extended HTTP_ONLY
 permit tcp 172.22.34.96 0.0.0.15 host 172.22.34.62 eq www
 permit icmp 172.22.34.96 0.0.0.15 host 172.22.34.62
exit
interface GigabitEthernet0/0
 ip access-group 100 in
exit
interface GigabitEthernet0/1
 ip access-group HTTP_ONLY in
```

## Verification

Run on R1:

```text
show access-lists
show ip interface brief
show ip route
show ip interface g0/0
show ip interface g0/1
show running-config | include access-group
```

Observed results:

- All three routed interfaces are up/up.
- All three LAN prefixes appear as directly connected routes.
- ACL 100 is applied inbound on G0/0.
- HTTP_ONLY is applied inbound on G0/1.
- The corrected configuration was saved to startup-config.

### Troubleshooting

G0/1 initially had ACL 100 assigned instead of HTTP_ONLY. The incorrect inbound assignment was removed, HTTP_ONLY was applied, and the interface configuration was verified again.

### End-to-end test cases

| Test | Expected | Evidence |
| --- | --- | --- |
| PC1 FTP to 172.22.34.62 | Permit | Not recorded |
| PC2 HTTP to 172.22.34.62 | Permit | Not recorded |
| PC2 FTP to 172.22.34.62 | Deny | Not recorded |
| PC1 and PC2 ping server | Permit | Not recorded |
| PC1 ping PC2 | Deny | Not recorded |

Open the server address in the PC web browser for HTTP tests; use `ftp 172.22.34.62` and `ping 172.22.34.62` in the PC command prompt for FTP and ICMP tests.

## Skills demonstrated

- VLSM and wildcard masks
- IPv4 routing and network segmentation
- Numbered and named extended ACLs
- Inbound traffic filtering and implicit deny
- Configuration verification and troubleshooting

## Result screenshots

R1's output shows ACL 100 and HTTP_ONLY, three routed interfaces up/up, all three connected LAN prefixes, and the inbound ACL assignments.

![R1 extended ACL rules, interface status, connected routes and inbound ACL assignments](10.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
