# CCNA 200-301 Study Labs and Notes

My networking study archive for CCNA preparation, with Cisco Packet Tracer activities, command notes, reference materials, and course-completion certificates.

Start with the [lab index](labs/README.md), browse the [study materials](docs/README.md), or view the [course-completion records](certs/README.md).

## Repository structure

```text
.
├── labs/
│   ├── 01-router-interfaces/ … 12-nat-ipv4/
│   ├── optional/           # DHCPv4, Layer 3 switching, and HSRP
│   └── topology/           # Standalone Packet Tracer project
├── docs/
│   ├── notes/              # Existing command and networking notes
│   ├── reference/cisco/    # ENSA, SRWE, and a skills assessment
│   ├── workbooks/          # Subnetting and VLSM exercises
│   ├── lab-writeup-template.md
│   └── file-migration.md
└── certs/
    ├── networking/         # ITcert CCNA preparation course
    └── cloud/              # AWS Academy and Udemy course records
```

## Topics included

| Area                                      | Activities                              |
| ----------------------------------------- | --------------------------------------- |
| Router interfaces and addressing          | Lab 01                                  |
| VLANs, trunks, and inter-VLAN routing     | Labs 02–04; optional Layer 3 switching |
| EtherChannel                              | Lab 05                                  |
| IPv4 and IPv6 static and default routing  | Lab 06                                  |
| Single-area OSPFv2                        | Labs 07–08                             |
| Standard and extended IPv4 ACLs           | Labs 09–11                             |
| IPv4 NAT                                  | Lab 12                                  |
| Address assignment and gateway redundancy | Optional DHCPv4 and HSRP                |
| Subnetting and VLSM                       | Study workbooks                         |

The [lab index](labs/README.md) links to each activity and its guide. This collection contains selected study materials; it is not a complete exam syllabus.

## How to use

1. Install Cisco Packet Tracer through [Cisco Networking Academy](https://www.netacad.com/courses/packet-tracer).
2. Clone or download this repository, then choose an activity from the [lab index](labs/README.md).
3. Open the activity's `.pka` file in Packet Tracer and follow its embedded instructions. Open the standalone `.pkt` file to inspect the topology project.
4. Use the [study materials index](docs/README.md) to find related notes and references.
5. Record your configuration, verification results, and troubleshooting with the [lab write-up template](docs/lab-writeup-template.md).

## Lab results

All 12 core labs include screenshots of their topology and captured device output. Expand the gallery and select a preview to open the lab's full results and captions.

<details>
<summary>View result screenshots for all 12 labs</summary>

| Labs 01–06 | Labs 07–12 |
| --- | --- |
| **[01 — Router interfaces](labs/01-router-interfaces/README.md#result-screenshots)**<br/>[![R1 interface status and IPv4 routes](labs/01-router-interfaces/1.png)](labs/01-router-interfaces/README.md#result-screenshots) | **[07 — Modify OSPFv2](labs/07-modify-ospfv2/README.md#result-screenshots)**<br/>[![R1 OSPF neighbors, timers, cost and routes](labs/07-modify-ospfv2/07.png)](labs/07-modify-ospfv2/README.md#result-screenshots) |
| **[02 — VLAN configuration](labs/02-vlan-configuration/README.md#result-screenshots)**<br/>[![S3 data and voice VLAN verification](labs/02-vlan-configuration/2.png)](labs/02-vlan-configuration/README.md#result-screenshots) | **[08 — Configure OSPFv2](labs/08-configure-ospfv2/README.md#result-screenshots)**<br/>[![BC-1 OSPF neighbors, DR role and routes](labs/08-configure-ospfv2/08.png)](labs/08-configure-ospfv2/README.md#result-screenshots) |
| **[03 — Trunks](labs/03-trunks/README.md#result-screenshots)**<br/>[![Lab 03 topology and S3 VLAN and access-port output](labs/03-trunks/03.png)](labs/03-trunks/README.md#result-screenshots) | **[09 — Standard IPv4 ACLs](labs/09-standard-ipv4-acls/README.md#result-screenshots)**<br/>[![R3 standard ACL assignment and permit and deny counters](labs/09-standard-ipv4-acls/result.png)](labs/09-standard-ipv4-acls/README.md#result-screenshots) |
| **[04 — Router-on-a-stick](labs/04-router-on-a-stick/README.md#result-screenshots)**<br/>[![S1 trunk and R1 subinterface verification](labs/04-router-on-a-stick/04.png)](labs/04-router-on-a-stick/README.md#result-screenshots) | **[10 — Extended ACLs: scenario 1](labs/10-extended-ipv4-acls-scenario-1/README.md#result-screenshots)**<br/>[![R1 extended ACLs, interfaces and connected routes](labs/10-extended-ipv4-acls-scenario-1/10.png)](labs/10-extended-ipv4-acls-scenario-1/README.md#result-screenshots) |
| **[05 — EtherChannel](labs/05-etherchannel/README.md#result-screenshots)**<br/>[![S1 EtherChannel, trunk and STP verification](labs/05-etherchannel/05.png)](labs/05-etherchannel/README.md#result-screenshots) | **[11 — Extended ACLs: scenario 2](labs/11-extended-ipv4-acls-scenario-2/README.md#result-screenshots)**<br/>[![RT1 ACL rules, OSPF neighbor and remote routes](labs/11-extended-ipv4-acls-scenario-2/11.png)](labs/11-extended-ipv4-acls-scenario-2/README.md#result-screenshots) |
| **[06 — Static and default routes](labs/06-static-and-default-routes/README.md#result-screenshots)**<br/>[![Edge_Router IPv4 and IPv6 static routes](labs/06-static-and-default-routes/06.png)](labs/06-static-and-default-routes/README.md#result-screenshots) | **[12 — IPv4 NAT and PAT](labs/12-nat-ipv4/README.md#result-screenshots)**<br/>[![R2 NAT translations, statistics and configuration](labs/12-nat-ipv4/12.png)](labs/12-nat-ipv4/README.md#result-screenshots) |

</details>

Each lab README describes what its screenshots demonstrate and identifies tests that remain unrecorded. Lab 09 includes additional screenshots of the ACL configuration and permitted and denied ping tests.

The [command notes PDF](docs/notes/lab-command-notes.pdf) contains lab command sequences. Separate device configuration exports have not yet been added. Use the [lab write-up template](docs/lab-writeup-template.md) to record further configurations, test results and troubleshooting.

## Course completion

**Prep CCNA Routing and Switching — ITcert, November 18, 2022.** This is a certificate of completion for a CCNA preparation course. It documents completion of that training; it is not the Cisco CCNA certification.

[View the ITcert certificate](certs/networking/itcert-ccna-prep.jpg) or [browse all course-completion records](certs/README.md).

## Sources and file locations

The collection includes third-party course materials. See the [source and usage notes](docs/README.md#sources-and-usage) for context.

Files have been grouped and renamed for easier navigation. The [file migration map](docs/file-migration.md) lists every previous and current location.
