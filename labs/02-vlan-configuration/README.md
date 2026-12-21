# Lab 02 — VLAN Configuration

Cisco Packet Tracer | CCNA 200-301

## Overview

Create and name VLANs across three switches, assign access ports to the appropriate VLANs, and configure a dedicated voice VLAN for an IP phone and its connected workstation. This lab demonstrates Layer 2 network segmentation and basic QoS classification.

## Topology

```mermaid
flowchart TD
    S1["S1"] ---|"G0/1"| S2["S2"]
    S1 ---|"G0/2"| S3["S3"]
    S2 ---|"Fa0/11 · VLAN 10"| PC1["PC1 · 172.17.10.21"]
    S2 ---|"Fa0/18 · VLAN 20"| PC2["PC2 · 172.17.20.22"]
    S2 ---|"Fa0/6 · VLAN 30"| PC3["PC3 · 172.17.30.23"]
    S3 ---|"Fa0/11 · Data 10 / Voice 150"| PHONE["IP Phone"]
    PHONE --- PC4["PC4 · 172.17.10.24"]
    S3 ---|"Fa0/18 · VLAN 20"| PC5["PC5 · 172.17.20.25"]
    S3 ---|"Fa0/6 · VLAN 30"| PC6["PC6 · 172.17.30.26"]
```

## VLAN plan

| VLAN | Name | Network | Purpose |
| --- | --- | --- | --- |
| 10 | Faculty/Staff | 172.17.10.0/24 | Staff data |
| 20 | Students | 172.17.20.0/24 | Student data |
| 30 | Guest(Default) | 172.17.30.0/24 | Guest data |
| 99 | Management&Native | Not specified | Management and native VLAN |
| 150 | VOICE | Not specified | IP telephony |

## Access port assignments

| Switch | Interface | Data VLAN | Voice VLAN |
| --- | --- | --- | --- |
| S2 | Fa0/11 | 10 | — |
| S2 | Fa0/18 | 20 | — |
| S2 | Fa0/6 | 30 | — |
| S3 | Fa0/11 | 10 | 150 |
| S3 | Fa0/18 | 20 | — |
| S3 | Fa0/6 | 30 | — |

## Configuration

Create the following VLANs on S1, S2 and S3:

```text
vlan 10
 name Faculty/Staff
vlan 20
 name Students
vlan 30
 name Guest(Default)
vlan 99
 name Management&Native
vlan 150
 name VOICE
```

Configure access ports on S2 and S3:

```text
interface FastEthernet0/11
 switchport mode access
 switchport access vlan 10
exit
interface FastEthernet0/18
 switchport mode access
 switchport access vlan 20
exit
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 30
exit
```

Configure the IP phone port on S3:

```text
interface FastEthernet0/11
 mls qos trust cos
 switchport voice vlan 150
```

The port carries workstation data in VLAN 10 and phone traffic in VLAN 150. Trusting CoS allows the switch to use incoming Layer 2 priority markings when QoS is enabled and supported; it does not independently guarantee bandwidth.

## Verification

Run on S3:

```text
show vlan brief
show interfaces f0/11 switchport
```

Expected results:

- VLANs 10, 20, 30, 99 and 150 exist and are active.
- Fa0/11, Fa0/18 and Fa0/6 are assigned to their respective data VLANs.
- Fa0/11 has access VLAN 10 and voice VLAN 150.
- The inter-switch links remain access links in VLAN 1 until trunking is configured.

### Connectivity test

From PC1:

```text
ping 172.17.10.24
```

Expected: the ping fails after the access VLAN assignments because the inter-switch links do not yet carry VLAN 10. Configuring 802.1Q trunk links is the next step, covered in Lab 03. Different VLANs also require Layer 3 routing to communicate.

The screenshot below records S3's VLAN and switchport verification. The connectivity test result remains unrecorded.

## Skills demonstrated

- Layer 2 network segmentation
- VLAN creation and access port assignment
- Dedicated data and voice VLANs
- Class of Service (CoS) trust
- VLAN verification and connectivity troubleshooting

## Result screenshots

S3's VLAN database lists VLANs 10, 20, 30, 99 and 150. The Fa0/11 switchport output confirms access VLAN 10 and voice VLAN 150.

![S3 VLAN membership and data and voice VLAN settings on Fa0/11](2.png)

## Lab file

Open the Packet Tracer activity (.pka) in this directory using Cisco Packet Tracer.
