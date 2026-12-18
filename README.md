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

| Area | Activities |
| --- | --- |
| Router interfaces and addressing | Lab 01 |
| VLANs, trunks, and inter-VLAN routing | Labs 02–04; optional Layer 3 switching |
| EtherChannel | Lab 05 |
| IPv4 and IPv6 static and default routing | Lab 06 |
| Single-area OSPFv2 | Labs 07–08 |
| Standard and extended IPv4 ACLs | Labs 09–11 |
| IPv4 NAT | Lab 12 |
| Address assignment and gateway redundancy | Optional DHCPv4 and HSRP |
| Subnetting and VLSM | Study workbooks |

The [lab index](labs/README.md) links to each activity and its guide. This collection contains selected study materials; it is not a complete exam syllabus.

## How to use

1. Install Cisco Packet Tracer through [Cisco Networking Academy](https://www.netacad.com/courses/packet-tracer).
2. Clone or download this repository, then choose an activity from the [lab index](labs/README.md).
3. Open the activity's `.pka` file in Packet Tracer and follow its embedded instructions. Open the standalone `.pkt` file to inspect the topology project.
4. Use the [study materials index](docs/README.md) to find related notes and references.
5. Record your configuration, verification results, and troubleshooting with the [lab write-up template](docs/lab-writeup-template.md).

## Reviewable lab evidence

The existing [command notes PDF](docs/notes/lab-command-notes.pdf) contains lab command sequences. Each activity folder includes a study goal and suggested checks. Separate device configuration exports and recorded test results have not yet been added to those folders.

For a completed lab write-up, add a topology image, device configurations, expected and observed test results, and a short explanation of any problems solved. The template provides a consistent format for these additions.

## Course completion

**Prep CCNA Routing and Switching — ITcert, November 18, 2022.** This is a certificate of completion for a CCNA preparation course. It documents completion of that training; it is not the Cisco CCNA certification.

[View the ITcert certificate](certs/networking/itcert-ccna-prep.jpg) or [browse all course-completion records](certs/README.md).

## Sources and file locations

The collection includes third-party course materials. See the [source and usage notes](docs/README.md#sources-and-usage) for context.

Files have been grouped and renamed for easier navigation. The [file migration map](docs/file-migration.md) lists every previous and current location.
