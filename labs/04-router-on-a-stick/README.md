# Configure Router-on-a-Stick Inter-VLAN Routing

Cisco Packet Tracer | CCNA 200-301

## Overview

Configure two VLANs on a Layer 2 switch and enable communication between them using a single physical router interface. Implement IEEE 802.1Q trunking and router subinterfaces that act as the default gateways for each VLAN.

## Topology

```mermaid
flowchart TD
    R1["R1 · G0/0<br/>G0/0.10 · 172.17.10.1/24<br/>G0/0.30 · 172.17.30.1/24"]
    R1 ---|"802.1Q trunk · VLANs 10 and 30"| S1["S1 · G0/1"]
    S1 ---|"F0/11 · Access VLAN 10"| PC1["PC1 · 172.17.10.10/24"]
    S1 ---|"F0/6 · Access VLAN 30"| PC3["PC3 · 172.17.30.10/24"]
```

## Addressing

| Device | Interface | IPv4 address | Default gateway |
| --- | --- | --- | --- |
| R1 | G0/0.10 | 172.17.10.1/24 | N/A |
| R1 | G0/0.30 | 172.17.30.1/24 | N/A |
| PC1 | NIC | 172.17.10.10/24 | 172.17.10.1 |
| PC3 | NIC | 172.17.30.10/24 | 172.17.30.1 |

## VLAN design

| VLAN | Network | Switch interface | Router subinterface |
| --- | --- | --- | --- |
| 10 | 172.17.10.0/24 | F0/11 | G0/0.10 |
| 30 | 172.17.30.0/24 | F0/6 | G0/0.30 |
| Trunk | VLANs 10 and 30 | G0/1 | G0/0 |

## 1. S1 — VLAN and access-port configuration

```text
configure terminal
vlan 10
exit
vlan 30
exit
interface FastEthernet0/11
 switchport mode access
 switchport access vlan 10
exit
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 30
end
```

Verify VLAN membership:

```text
show vlan brief
```

At this stage, PC1 and PC3 are members of separate Layer 2 broadcast domains and cannot communicate without Layer 3 routing.

## 2. R1 — Router subinterfaces

```text
configure terminal
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 172.17.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 172.17.30.1 255.255.255.0
exit
interface GigabitEthernet0/0
 no shutdown
end
```

Each subinterface handles traffic for its assigned VLAN and provides a default gateway. Both subinterfaces depend on the physical G0/0 interface being operational. No IP address is needed on the parent interface for this design.

Verify interface status and routing:

```text
show ip interface brief
show ip route
```

The router subinterfaces alone are insufficient until the switch uplink is configured to carry the tagged VLAN traffic.

## 3. S1 — Trunk configuration

```text
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
end
```

This trunk carries VLAN 10 and VLAN 30 between S1 and R1. With the default allowed VLAN list, both VLANs can traverse the trunk.

## 4. Verification

### S1 — VLAN and trunk verification

```text
show vlan brief
show interfaces trunk
show interfaces g0/1 switchport
```

Expected VLAN membership excerpt:

```text
VLAN  Name       Status  Ports
10    VLAN0010   active  Fa0/11
30    VLAN0030   active  Fa0/6
```

Expected trunk excerpt:

```text
Port   Mode  Encapsulation  Status    Native vlan
Gi0/1  on    802.1q         trunking  1
```

The trunk port no longer appears as an access port in the VLAN membership list. Confirm its status using the trunk-specific show command.

### R1 — Subinterface and route verification

```text
show ip interface brief
show ip route
```

Expected interface status excerpt:

```text
Interface              IP-Address      Status  Protocol
GigabitEthernet0/0     unassigned      up      up
GigabitEthernet0/0.10  172.17.10.1     up      up
GigabitEthernet0/0.30  172.17.30.1     up      up
```

Expected connected routes:

```text
C 172.17.10.0/24 is directly connected, GigabitEthernet0/0.10
C 172.17.30.0/24 is directly connected, GigabitEthernet0/0.30
```

The two networks are directly connected to R1; no static routes or dynamic routing protocol are required.

## 5. Connectivity tests

### PC1

```text
ping 172.17.10.1
ping 172.17.30.10
```

### PC3

```text
ping 172.17.30.1
ping 172.17.10.10
```

| Stage | Test | Expected | Observed |
| --- | --- | --- | --- |
| VLANs only | PC1 to PC3 | Fail | Not recorded |
| Router subinterfaces enabled, no switch trunk | PC1 to PC3 | Fail | Not recorded |
| Full configuration | PC1 to its gateway | Success | Not recorded |
| Full configuration | PC3 to its gateway | Success | Not recorded |
| Full configuration | PC1 to PC3 | Success | Not recorded |
| Full configuration | PC3 to PC1 | Success | Not recorded |

The ping results above remain unrecorded. The screenshot below records S1's VLAN and trunk status and R1's subinterfaces and connected routes.

## Traffic flow

When PC1 sends traffic to PC3, it forwards the packet to its default gateway. S1 tags the frame with VLAN 10 on the trunk. R1 receives it on G0/0.10, routes the packet to the connected VLAN 30 network, and transmits a frame tagged with VLAN 30 through the same physical link. S1 delivers the frame untagged to PC3's access port.

## Skills demonstrated

- VLAN creation and Layer 2 segmentation
- Access port and IEEE 802.1Q trunk configuration
- Router-on-a-stick architecture
- Router subinterfaces and default gateways
- Connected IPv4 routing
- VLAN, trunk, and connectivity troubleshooting

## Result screenshots

S1's G0/1 trunk carries VLANs 10 and 30. R1's corresponding subinterfaces are up/up, and both LAN prefixes appear as connected routes.

![S1 VLAN and trunk output alongside R1 subinterface configuration and routes](04.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
