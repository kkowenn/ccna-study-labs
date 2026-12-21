# Configure Router Interfaces

Cisco Packet Tracer | CCNA 200-301

## Overview

Configure IPv4 and IPv6 addressing on two routers and their connected LAN devices. Enable router interfaces, assign default gateways to end hosts, and verify Layer 3 connectivity between LANs and a preconfigured dual-stack server.

## Topology

```mermaid
flowchart TD
    P1["PC1 · 172.16.20.10/25"] ---|"172.16.20.0/25"| R1["R1 · IPv4"]
    P2["PC2 · 172.16.20.138/25"] ---|"172.16.20.128/25"| R1
    R1 ---|"S0/0/0"| WAN["Preconfigured WAN"]
    P3["PC3 · 2001:db8:c0de:12::a/64"] ---|"2001:db8:c0de:12::/64"| R2["R2 · IPv6"]
    P4["PC4 · 2001:db8:c0de:13::a/64"] ---|"2001:db8:c0de:13::/64"| R2
    R2 ---|"S0/0/1"| WAN
    WAN --- SERVER["Dual Stack Server"]
```

The diagram represents logical connectivity. The supplied addressing table does not specify the WAN-side topology or server addresses.

## Addressing

### IPv4 — R1 and LAN devices

| Device | Interface | Address            | Default gateway |
| ------ | --------- | ------------------ | --------------- |
| R1     | G0/0      | 172.16.20.1/25     | N/A             |
| R1     | G0/1      | 172.16.20.129/25   | N/A             |
| R1     | S0/0/0    | 209.165.200.225/30 | N/A             |
| PC1    | NIC       | 172.16.20.10/25    | 172.16.20.1     |
| PC2    | NIC       | 172.16.20.138/25   | 172.16.20.129   |

### IPv4 subnetting

| LAN   | Network          | Subnet mask     | Usable range       | Broadcast     |
| ----- | ---------------- | --------------- | ------------------ | ------------- |
| LAN 1 | 172.16.20.0/25   | 255.255.255.128 | 172.16.20.1–126   | 172.16.20.127 |
| LAN 2 | 172.16.20.128/25 | 255.255.255.128 | 172.16.20.129–254 | 172.16.20.255 |

### IPv6 — R2 and LAN devices

| Device | Interface | Address                | Default gateway |
| ------ | --------- | ---------------------- | --------------- |
| R2     | G0/0      | 2001:db8:c0de:12::1/64 | N/A             |
| R2     | G0/1      | 2001:db8:c0de:13::1/64 | N/A             |
| R2     | S0/0/1    | 2001:db8:c0de:11::1/64 | N/A             |
| R2     | S0/0/1    | fe80::2                | N/A             |
| PC3    | NIC       | 2001:db8:c0de:12::a/64 | fe80::2         |
| PC4    | NIC       | 2001:db8:c0de:13::a/64 | fe80::2         |

## 1. R1 — Configure IPv4 interfaces

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip address 172.16.20.1 255.255.255.128
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 172.16.20.129 255.255.255.128
 no shutdown
end
```

R1's serial interface is already configured and should remain unchanged.

Configure PC1 and PC2 through Desktop > IP Configuration in Packet Tracer, using the IPv4 addressing table above.

### Verify IPv4 interfaces and routes

```text
show ip interface brief
show ip route
```

Expected connected LAN routes:

```text
C 172.16.20.0/25 is directly connected, GigabitEthernet0/0
C 172.16.20.128/25 is directly connected, GigabitEthernet0/1
```

Both LAN interfaces should be up/up with their assigned IPv4 addresses.

## 2. R2 — Configure IPv6 interfaces

```text
enable
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address 2001:db8:c0de:12::1/64
 ipv6 address fe80::2 link-local
 no shutdown
exit
interface GigabitEthernet0/1
 ipv6 address 2001:db8:c0de:13::1/64
 ipv6 address fe80::2 link-local
 no shutdown
end
```

The serial interface is already configured and should remain unchanged.

The activity specifies fe80::2 as the default gateway for PC3 and PC4, so the configuration explicitly sets this link-local address on both LAN interfaces. IPv6 link-local addresses have link scope; the same value can be used on separate links.

Configure PC3 and PC4 through Desktop > IP Configuration using their IPv6 addresses, /64 prefixes and link-local default gateways.

### Verify IPv6 interfaces and routes

```text
show ipv6 interface brief
show ipv6 interface g0/0
show ipv6 interface g0/1
show ipv6 route
```

Expected connected LAN prefixes:

```text
C 2001:DB8:C0DE:12::/64 [0/0]
  via GigabitEthernet0/0, directly connected
C 2001:DB8:C0DE:13::/64 [0/0]
  via GigabitEthernet0/1, directly connected
```

Both LAN interfaces should be up/up with the correct global unicast and link-local addresses. IPv6 unicast routing enables the router to forward packets between the IPv6 networks.

## 3. Verify connectivity

### PC1 — IPv4

```text
ping 172.16.20.1
ping 172.16.20.138
```

### PC2 — IPv4

```text
ping 172.16.20.129
ping 172.16.20.10
```

### PC3 — IPv6

```text
ping 2001:db8:c0de:12::1
ping 2001:db8:c0de:13::a
```

### PC4 — IPv6

```text
ping 2001:db8:c0de:13::1
ping 2001:db8:c0de:12::a
```

### Dual Stack Server

Retrieve the server's IPv4 and IPv6 addresses from its existing IP configuration in Packet Tracer. Test its IPv4 address from PC1 and PC2, and its IPv6 address from PC3 and PC4.

Server reachability depends on the preconfigured WAN routes and return paths. No additional static or dynamic routing configuration is specified by this activity.

## Test results

| Source      | Destination                | Expected | Observed     |
| ----------- | -------------------------- | -------- | ------------ |
| PC1         | IPv4 default gateway       | Success  | Not recorded |
| PC2         | IPv4 default gateway       | Success  | Not recorded |
| PC1         | PC2                        | Success  | Not recorded |
| PC3         | R2 G0/0 IPv6 address       | Success  | Not recorded |
| PC4         | R2 G0/1 IPv6 address       | Success  | Not recorded |
| PC3         | PC4                        | Success  | Not recorded |
| PC1 and PC2 | Dual Stack Server via IPv4 | Success  | Not recorded |
| PC3 and PC4 | Dual Stack Server via IPv6 | Success  | Not recorded |

The ping results above remain unrecorded. The screenshot below captures R1's IPv4 interface status and routing table.

## Skills demonstrated

- Cisco IOS router interface configuration
- IPv4 subnetting and /25 subnet masks
- IPv6 global unicast and link-local addressing
- IPv6 unicast routing
- End-device IP addressing and default gateways
- Connected route verification
- IPv4 and IPv6 connectivity testing

## Result screenshots

R1's LAN and serial interfaces are up/up. The routing table shows the connected IPv4 LANs and the default route through the WAN.

![R1 interface status and IPv4 routing table](1.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
