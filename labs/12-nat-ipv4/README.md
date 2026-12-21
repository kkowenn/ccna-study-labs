# Lab 12 — IPv4 NAT and PAT

Cisco Packet Tracer | CCNA 200-301

## Overview

Configure R2 as the NAT boundary for three internal LANs. Dynamic NAT with Port Address Translation (PAT) shares a single external IPv4 address for outbound connections. A separate static NAT mapping exposes an internal server through a dedicated external address in the simulated network.

## Topology

```mermaid
flowchart LR
    PC1["PC1 · 192.168.10.10"] --- S1["S1"] --- R1["R1"]
    R1 ---|"10.1.1.0/30"| R2["R2 · NAT/PAT"]
    SERVER["local.pka · 192.168.20.254"] --- S2["S2"] --- R2
    PC2["PC2 · 192.168.30.10"] --- S3["S3"] --- R3["R3"]
    R3 ---|"10.2.2.0/30"| R2
    R2 ---|"209.165.200.224/27"| WAN["Simulated Internet"]
    WAN --- OUT["Outside PC · 209.165.201.14"]
    WAN --- WEB["cisco.pka · 209.165.201.30"]
```

## Addressing

| Network or link | Prefix | R2 interface |
| --- | --- | --- |
| LAN1 | 192.168.10.0/24 | S0/0/0 via R1 |
| LAN2 | 192.168.20.0/24 | F0/0 |
| LAN3 | 192.168.30.0/24 | S0/0/1 via R3 |
| R1–R2 | 10.1.1.0/30 | 10.1.1.2 |
| R2–R3 | 10.2.2.0/30 | 10.2.2.1 |
| Outside link | 209.165.200.224/27 | S0/1/0 (209.165.200.225) |

### NAT address allocation

The translated address block is 209.165.202.128/30.

| Address | Purpose |
| --- | --- |
| 209.165.202.128 | Network address |
| 209.165.202.129 | PAT pool (shared external address) |
| 209.165.202.130 | Static NAT for 192.168.20.254 |
| 209.165.202.131 | Broadcast address |

## R2 configuration

Relevant NAT configuration:

```text
ip access-list standard R2NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
exit
ip nat pool R2POOL 209.165.202.129 209.165.202.129 netmask 255.255.255.252
ip nat inside source list R2NAT pool R2POOL overload
ip nat inside source static 192.168.20.254 209.165.202.130
interface FastEthernet0/0
 ip nat inside
exit
interface Serial0/0/0
 ip nat inside
exit
interface Serial0/0/1
 ip nat inside
exit
interface Serial0/1/0
 ip nat outside
```

## Verification

On PC1, generate outbound traffic:

```text
ping 209.165.201.14
```

Then run on R2:

```text
show ip nat translations
show ip nat statistics
show access-lists
show ip interface brief
show running-config | include ip nat
```

### Observed results

PC1 successfully reached the outside PC with four replies and 0% packet loss.

Representative NAT table from the lab:

```text
Pro  Inside global      Inside local       Outside local     Outside global
icmp 209.165.202.129:1  192.168.10.10:1    209.165.201.14:1  209.165.201.14:1
icmp 209.165.202.129:2  192.168.10.10:2    209.165.201.14:2  209.165.201.14:2
icmp 209.165.202.129:3  192.168.10.10:3    209.165.201.14:3  209.165.201.14:3
icmp 209.165.202.129:4  192.168.10.10:4    209.165.201.14:4  209.165.201.14:4
---  209.165.202.130    192.168.20.254    ---               ---
```

| Metric | Observed |
| --- | --- |
| Total translations | 5 |
| Static mappings | 1 |
| Dynamic translations | 4 |
| NAT hits | 4 |
| NAT lookup misses | 13 |
| NAT pool allocation | 1/1 addresses |
| Pool allocation misses | 0 |
| LAN1 ACL matches | 8 |

The ICMP entries confirm that PC1's private address was translated to the configured PAT address. The identifiers distinguish separate ICMP exchanges; they are not TCP or UDP port numbers. The static mapping is present, but inbound reachability from the outside PC and PAT from the remaining LANs were not independently tested in the recorded output.

## Skills demonstrated

- IPv4 NAT and PAT overload
- Static one-to-one NAT
- Standard named ACLs for NAT traffic selection
- NAT inside/outside interface classification
- Multi-router IPv4 topology and connectivity testing
- NAT translation table and statistics analysis

## Result screenshots

R2's NAT table shows four dynamic ICMP translations using 209.165.202.129 and the static mapping for 192.168.20.254. The capture also includes NAT statistics, ACL match counters, interface status and the NAT configuration.

![R2 NAT translations, statistics, ACL matches, interfaces and NAT configuration](12.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
