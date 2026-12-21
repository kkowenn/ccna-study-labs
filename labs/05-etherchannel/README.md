# Configure EtherChannel

Cisco Packet Tracer | CCNA 200-301

## Overview

Configure three interconnected Layer 2 switches with redundant uplinks using Cisco PAgP and standards-based LACP. Bundle physical links into logical trunk interfaces to increase aggregate capacity, provide member-link redundancy, and integrate link aggregation with Spanning Tree Protocol (STP).

## Topology

```mermaid
flowchart TD
    S1["S1 · VLAN 1 STP Root"]
    S2["S2"]
    S3["S3"]
    S1 ===|"Po2 · LACP active/active · 2 × Gigabit Ethernet"| S2
    S1 ===|"Po1 · PAgP desirable/desirable · 2 × Fast Ethernet"| S3
    S2 ===|"Po3 · LACP passive/active · 2 × Fast Ethernet"| S3
```

## Port-channel design

| Group | Switch A | Switch B | Protocol | Negotiation |
| --- | --- | --- | --- | --- |
| Po1 | S1 F0/21–22 | S3 F0/21–22 | PAgP | Desirable / Desirable |
| Po2 | S1 G0/1–2 | S2 G0/1–2 | LACP | Active / Active |
| Po3 | S2 F0/23–24 | S3 F0/23–24 | LACP | Passive / Active |

All port channels are Layer 2 IEEE 802.1Q trunks.

## 1. Basic switch configuration

Set each switch's hostname to S1, S2, or S3 as appropriate. Check interfaces and trunk settings before bundling.

```text
show interfaces status
show interfaces trunk
show etherchannel summary
```

Member interfaces must have matching speed, duplex, access/trunk mode, native VLAN and allowed VLAN list. Shut down the member ports at both ends of each link bundle before configuring its channel group to avoid temporary inconsistencies.

## 2. Configure EtherChannels

Run the following in global configuration mode on each switch. Keep the member interfaces shut down until both ends of all bundles are consistently configured.

### S1

```text
hostname S1
interface range FastEthernet0/21 - 22
 shutdown
 switchport mode trunk
 channel-group 1 mode desirable
exit
interface Port-channel1
 switchport mode trunk
exit
interface range GigabitEthernet0/1 - 2
 shutdown
 switchport mode trunk
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
exit
```

### S2

```text
hostname S2
interface range GigabitEthernet0/1 - 2
 shutdown
 switchport mode trunk
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
exit
interface range FastEthernet0/23 - 24
 shutdown
 switchport mode trunk
 channel-group 3 mode passive
exit
interface Port-channel3
 switchport mode trunk
exit
```

### S3

```text
hostname S3
interface range FastEthernet0/21 - 22
 shutdown
 switchport mode trunk
 channel-group 1 mode desirable
exit
interface Port-channel1
 switchport mode trunk
exit
interface range FastEthernet0/23 - 24
 shutdown
 switchport mode trunk
 channel-group 3 mode active
exit
interface Port-channel3
 switchport mode trunk
exit
```

### Enable physical and logical interfaces

Once both ends of each bundle are configured, enable the corresponding ports.

S1:

```text
interface range f0/21 - 22
 no shutdown
exit
interface range g0/1 - 2
 no shutdown
exit
interface port-channel 1
 no shutdown
exit
interface port-channel 2
 no shutdown
```

S2:

```text
interface range g0/1 - 2
 no shutdown
exit
interface range f0/23 - 24
 no shutdown
exit
interface port-channel 2
 no shutdown
exit
interface port-channel 3
 no shutdown
```

S3:

```text
interface range f0/21 - 22
 no shutdown
exit
interface range f0/23 - 24
 no shutdown
exit
interface port-channel 1
 no shutdown
exit
interface port-channel 3
 no shutdown
```

## 3. Configure the STP root bridge

EtherChannel groups parallel links into a single logical STP interface, but the triangle of three port channels still creates a Layer 2 loop. STP must block an alternate path to prevent bridging loops.

Promote S1 to the root bridge for VLAN 1 so that its Gigabit EtherChannel can forward traffic.

```text
spanning-tree vlan 1 root primary
```

Alternatively, set S1's base bridge priority to 24576 if the other switches retain the default priority.

After STP converges, verify that S1 is the root bridge for VLAN 1 and that Po2 is forwarding. An alternate port on the S2–S3 EtherChannel may remain blocked for VLAN 1. A blocked logical port channel is not necessarily an EtherChannel negotiation failure.

## 4. Verification

Run on all switches:

```text
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 1
show interfaces status
```

### Expected EtherChannel summary

S1:

```text
Group  Port-channel  Protocol  Ports
1      Po1(SU)       PAgP      Fa0/21(P) Fa0/22(P)
2      Po2(SU)       LACP      Gi0/1(P) Gi0/2(P)
```

S2:

```text
Group  Port-channel  Protocol  Ports
2      Po2(SU)       LACP      Gi0/1(P) Gi0/2(P)
3      Po3(SU)       LACP      Fa0/23(P) Fa0/24(P)
```

S3:

```text
Group  Port-channel  Protocol  Ports
1      Po1(SU)       PAgP      Fa0/21(P) Fa0/22(P)
3      Po3(SU)       LACP      Fa0/23(P) Fa0/24(P)
```

- S: Layer 2 port channel.
- U: Port channel in use.
- P: Physical interface bundled in the port channel.
- D: Down.
- s: Suspended.

These are illustrative expected summaries, not captured device outputs.

### STP verification

On S1:

```text
show spanning-tree active
show spanning-tree vlan 1
```

Expected: S1 is the VLAN 1 root bridge and its operational port channels are designated and forwarding. The redundant triangle has no active Layer 2 forwarding loop.

## 5. Member-link redundancy test

In the lab, temporarily disable one member of Po2 on S1:

```text
configure terminal
interface GigabitEthernet0/1
 shutdown
end
show etherchannel summary
show spanning-tree vlan 1
```

Expected: Po2 remains operational through G0/2, provided no minimum-link requirement is configured. Restore the failed member:

```text
configure terminal
interface GigabitEthernet0/1
 no shutdown
end
show etherchannel summary
```

## Negotiation compatibility

| Protocol | Compatible modes | Incompatible example |
| --- | --- | --- |
| PAgP | Desirable / Desirable or Desirable / Auto | Auto / Auto |
| LACP | Active / Active or Active / Passive | Passive / Passive |
| Static | On / On | On / negotiated mode |

PAgP is Cisco-proprietary, while LACP is standards-based. Static mode does not negotiate with its peer. Channel-group IDs have local significance; the matching IDs in this lab are a naming convention.

## Test results

| Verification | Expected | Observed |
| --- | --- | --- |
| Po1 on S1 and S3 | PAgP, both members bundled | S1 verified in screenshot; S3 output not captured |
| Po2 on S1 and S2 | LACP, both members bundled | S1 verified in screenshot; S2 output not captured |
| Po3 on S2 and S3 | LACP, both members bundled | Not recorded |
| Trunk configuration | Logical port channels trunking | Po1 and Po2 verified on S1 |
| VLAN 1 root election | S1 root bridge | Verified on S1 |
| STP loop prevention | Redundant logical path blocked | Not recorded |
| Single member failure | Po2 remains operational | Not recorded |

The screenshot below records S1's EtherChannel, trunk and STP output. Checks without captured output remain unrecorded, including the suggested single-member failure test.

## Skills demonstrated

- Layer 2 EtherChannel and link aggregation
- PAgP and LACP negotiation
- Static IEEE 802.1Q trunk configuration
- Spanning Tree root bridge election
- Logical versus physical interface troubleshooting
- Redundant link failover and aggregate capacity

EtherChannel distributes traffic across member links using a load-balancing hash. Aggregate capacity can increase, but an individual flow is typically limited to one member link's capacity.

## Result screenshots

S1 shows Po1 using PAgP and Po2 using LACP, with both physical members bundled in each channel. Both port channels are trunking, and S1 is the VLAN 1 root bridge.

![S1 EtherChannel summary, trunk status and spanning-tree root verification](05.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
