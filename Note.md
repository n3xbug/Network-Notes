# Computer Networking - Complete Beginner-Friendly Video Notes (Ultra-Expanded Edition with Advanced Topics, Deep Dives, and Study Aids)

> **Coverage:** These notes follow the supplied video transcript in its original sequence, from the networking introduction through cryptography and encryption algorithms (approximately 00:00–4:28:49), with added technical clarifications, expanded firewall coverage, practical exercises, advanced follow-on topics, deep dives, interview questions, flashcards, and study aids.
>
> **How to use this file:** Read the explanations in order. Mermaid diagrams are included as visual illustrations; they render in many Markdown viewers, including GitHub. If your Markdown app does not render Mermaid, use the code blocks as flowchart descriptions.

---

# Table of Contents

* [2. Computer Networking Foundations](#2-computer-networking-foundations)
  * [2.1 What is a computer network?](#21-what-is-a-computer-network)
  * [2.2 What is a packet?](#22-what-is-a-packet)
  * [2.3 What is an IP address?](#23-what-is-an-ip-address)
  * [2.4 Host, client and server](#24-host-client-and-server)
  * [2.5 What is an ISP?](#25-what-is-an-isp)
  * [2.6 NIC, Ethernet and LAN port](#26-nic-ethernet-and-lan-port)
  * [2.7 MAC address](#27-mac-address)
* [3. Network Devices](#3-network-devices)
  * [3.1 Hub](#31-hub)
  * [3.2 Switch](#32-switch)
  * [3.3 Router](#33-router)
  * [3.4 Modem](#34-modem)
  * [3.5 Repeater](#35-repeater)
  * [3.6 Wireless access point](#36-wireless-access-point)
* [4. Network Topologies](#4-network-topologies)
  * [4.1 Bus topology](#41-bus-topology)
  * [4.2 Star topology](#42-star-topology)
  * [4.3 Ring topology](#43-ring-topology)
  * [4.4 Hybrid topology](#44-hybrid-topology)
  * [4.5 Mesh topology](#45-mesh-topology)
  * [4.6 Wireless topology](#46-wireless-topology)
* [5. OSI Model](#5-osi-model)
  * [5.1 What is the OSI model?](#51-what-is-the-osi-model)
  * [5.2 Layer 7 — Application](#52-layer-7--application)
  * [5.3 Layer 6 — Presentation](#53-layer-6--presentation)
  * [5.4 Layer 5 — Session](#54-layer-5--session)
  * [5.5 Layer 4 — Transport](#55-layer-4--transport)
  * [5.6 Layer 3 — Network](#56-layer-3--network)
  * [5.7 Layer 2 — Data Link](#57-layer-2--data-link)
  * [5.8 Layer 1 — Physical](#58-layer-1--physical)
* [6. TCP/IP Model](#6-tcpip-model)
  * [6.1 What is TCP/IP?](#61-what-is-tcpip)
  * [6.2 Four-layer and five-layer versions](#62-four-layer-and-five-layer-versions)
  * [6.3 OSI versus TCP/IP](#63-osi-versus-tcpip)
  * [6.4 Encapsulation and decapsulation](#64-encapsulation-and-decapsulation)
* [7. DHCP, ARP and DNS](#7-dhcp-arp-and-dns)
  * [7.1 DHCP](#71-dhcp)
  * [7.2 DORA process](#72-dora-process)
  * [7.3 ARP](#73-arp)
  * [7.4 DNS](#74-dns)
* [8. TCP — Transmission Control Protocol](#8-tcp--transmission-control-protocol)
  * [8.1 What is TCP?](#81-what-is-tcp)
  * [8.2 Sequence numbers](#82-sequence-numbers)
  * [8.3 Acknowledgement numbers](#83-acknowledgement-numbers)
  * [8.4 TCP header length / Data Offset](#84-tcp-header-length--data-offset)
  * [8.5 Reserved bits](#85-reserved-bits)
  * [8.6 TCP control flags](#86-tcp-control-flags)
  * [8.7 Window size and flow control](#87-window-size-and-flow-control)
  * [8.8 Checksum](#88-checksum)
  * [8.9 Urgent pointer and options](#89-urgent-pointer-and-options)
* [9. UDP — User Datagram Protocol](#9-udp--user-datagram-protocol)
  * [9.1 What is UDP?](#91-what-is-udp)
  * [9.2 UDP header](#92-udp-header)
  * [9.3 TCP versus UDP](#93-tcp-versus-udp)
* [10. Firewalls and Practical Windows Commands](#10-firewalls-and-practical-windows-commands)
  * [10.1 What is a firewall?](#101-what-is-a-firewall)
  * [10.2 The four firewall types](#102-the-four-firewall-types)
  * [10.3 Windows PowerShell commands](#103-windows-powershell-commands)
* [11. Cryptography](#11-cryptography)
  * [11.1 What is cryptography?](#111-what-is-cryptography)
  * [11.2 Basic terms](#112-basic-terms)
  * [11.3 Symmetric encryption](#113-symmetric-encryption)
  * [11.4 Diffie–Hellman key agreement](#114-diffiehellman-key-agreement)
  * [11.5 Asymmetric encryption](#115-asymmetric-encryption)
  * [11.6 Symmetric versus asymmetric](#116-symmetric-versus-asymmetric)
  * [11.7 Algorithms mentioned in the video](#117-algorithms-mentioned-in-the-video)
* [12. Conceptual Connections — How Everything Works Together](#12-conceptual-connections--how-everything-works-together)
  * [12.1 How the concepts link](#121-how-the-concepts-link)
  * [12.2 Opening a website — end to end](#122-opening-a-website--end-to-end)
* [13. Critical Analysis and Technical Clarifications](#13-critical-analysis-and-technical-clarifications)
* [14. Common Mistakes and Misconceptions](#14-common-mistakes-and-misconceptions)
* [15. Quick Revision Sheet](#15-quick-revision-sheet)
* [16. Ten Most Important Takeaways](#16-ten-most-important-takeaways)
* [17. Practical Exercises](#17-practical-exercises)
* [18. Subnetting and CIDR](#18-subnetting-and-cidr)
  * [18.1 Why subnetting matters](#181-why-subnetting-matters)
  * [18.2 Key terms](#182-key-terms)
  * [18.3 Common CIDR blocks](#183-common-cidr-blocks)
  * [18.4 Worked example: 192.168.1.0/26](#184-worked-example-1921681026)
  * [18.5 Private IP ranges (RFC 1918)](#185-private-ip-ranges-rfc-1918)
  * [18.6 Practice problems](#186-practice-problems)
* [19. VLANs and Trunking](#19-vlans-and-trunking)
  * [19.1 What is a VLAN?](#191-what-is-a-vlan)
  * [19.2 Access ports vs trunk ports](#192-access-ports-vs-trunk-ports)
  * [19.3 802.1Q tagging](#193-8021q-tagging)
  * [19.4 Inter-VLAN routing](#194-inter-vlan-routing)
  * [19.5 Common VLAN mistakes](#195-common-vlan-mistakes)
* [20. Routing Protocols](#20-routing-protocols)
  * [20.1 Static vs dynamic routing](#201-static-vs-dynamic-routing)
  * [20.2 Interior vs exterior protocols](#202-interior-vs-exterior-protocols)
  * [20.3 OSPF (Open Shortest Path First)](#203-ospf-open-shortest-path-first)
  * [20.4 BGP (Border Gateway Protocol)](#204-bgp-border-gateway-protocol)
  * [20.5 Route selection order (simplified)](#205-route-selection-order-simplified)
  * [20.6 Useful routing commands (Cisco-style)](#206-useful-routing-commands-cisco-style)
* [21. TLS/HTTPS Deep-Dive](#21-tlshttps-deep-dive)
  * [21.1 What TLS provides](#211-what-tls-provides)
  * [21.2 TLS 1.3 handshake (simplified)](#212-tls-13-handshake-simplified)
  * [21.3 Certificates and trust](#213-certificates-and-trust)
  * [21.4 Why HTTPS uses both asymmetric and symmetric crypto](#214-why-https-uses-both-asymmetric-and-symmetric-crypto)
  * [21.5 Common TLS issues](#215-common-tls-issues)
  * [21.6 Useful tools](#216-useful-tools)
* [22. IPv6 Essentials](#22-ipv6-essentials)
  * [22.1 Why IPv6?](#221-why-ipv6)
  * [22.2 Address format](#222-address-format)
  * [22.3 Address types](#223-address-types)
  * [22.4 Key differences from IPv4](#224-key-differences-from-ipv4)
  * [22.5 Neighbor Discovery (NDP)](#225-neighbor-discovery-ndp)
  * [22.6 SLAAC (Stateless Address Autoconfiguration)](#226-slaac-stateless-address-autoconfiguration)
* [23. Wireshark Lab Guide](#23-wireshark-lab-guide)
  * [23.1 Setup](#231-setup)
  * [23.2 Essential display filters](#232-essential-display-filters)
  * [23.3 Lab 1 — Capture a TCP handshake](#233-lab-1--capture-a-tcp-handshake)
  * [23.4 Lab 2 — Capture DNS](#234-lab-2--capture-dns)
  * [23.5 Lab 3 — Capture DHCP](#235-lab-3--capture-dhcp)
  * [23.6 Lab 4 — Capture ARP](#236-lab-4--capture-arp)
  * [23.7 Lab 5 — Capture TLS handshake](#237-lab-5--capture-tls-handshake)
  * [23.8 Lab 6 — Analyze a slow connection](#238-lab-6--analyze-a-slow-connection)
* [24. Network Security Fundamentals](#24-network-security-fundamentals)
  * [24.1 Defense in depth](#241-defense-in-depth)
  * [24.2 Common attack types](#242-common-attack-types)
  * [24.3 VPN basics](#243-vpn-basics)
  * [24.4 Zero trust](#244-zero-trust)
  * [24.5 Security best practices](#245-security-best-practices)
* [25. Cloud Networking Basics](#25-cloud-networking-basics)
  * [25.1 What changes in the cloud](#251-what-changes-in-the-cloud)
  * [25.2 Key cloud networking concepts](#252-key-cloud-networking-concepts)
  * [25.3 VPC design basics](#253-vpc-design-basics)
  * [25.4 Common cloud networking patterns](#254-common-cloud-networking-patterns)
  * [25.5 Cloud security considerations](#255-cloud-security-considerations)
* [26. Interview Questions and Answers](#26-interview-questions-and-answers)
  * [26.1 Beginner](#261-beginner)
  * [26.2 Intermediate](#262-intermediate)
  * [26.3 Advanced](#263-advanced)
  * [26.4 Scenario-based](#264-scenario-based)
* [27. Flashcards (Q&A Format)](#27-flashcards-qa-format)
* [28. Port Numbers Reference](#28-port-numbers-reference)
  * [28.1 Well-known ports (0–1023)](#281-well-known-ports-01023)
  * [28.2 Registered ports (1024–49151) — selected](#282-registered-ports-102449151--selected)
  * [28.3 Ephemeral ports (49152–65535)](#283-ephemeral-ports-4915265535)
* [29. Cable Types and Connectors](#29-cable-types-and-connectors)
  * [29.1 Copper Ethernet cables](#291-copper-ethernet-cables)
  * [29.2 Connectors](#292-connectors)
  * [29.3 Fiber optic](#293-fiber-optic)
  * [29.4 Straight-through vs crossover](#294-straight-through-vs-crossover)
* [30. Network Troubleshooting Methodology](#30-network-troubleshooting-methodology)
  * [30.1 Structured approach](#301-structured-approach)
  * [30.2 OSI-model troubleshooting](#302-osi-model-troubleshooting)
  * [30.3 Common symptoms and causes](#303-common-symptoms-and-causes)
  * [30.4 Useful tools](#304-useful-tools)
* [31. Network Performance Metrics](#31-network-performance-metrics)
  * [31.1 Key metrics](#311-key-metrics)
  * [31.2 Bandwidth-delay product (BDP)](#312-bandwidth-delay-product-bdp)
  * [31.3 QoS (Quality of Service)](#313-qos-quality-of-service)
  * [31.4 Measuring performance](#314-measuring-performance)
* [32. Wireless Networking Deep-Dive](#32-wireless-networking-deep-dive)
  * [32.1 Wi-Fi standards](#321-wi-fi-standards)
  * [32.2 Frequency bands](#322-frequency-bands)
  * [32.3 Channel width](#323-channel-width)
  * [32.4 Security](#324-security)
  * [32.5 Wi-Fi troubleshooting](#325-wi-fi-troubleshooting)
  * [32.6 Site survey](#326-site-survey)
* [33. Network Documentation and Diagrams](#33-network-documentation-and-diagrams)
  * [33.1 Why document](#331-why-document)
  * [33.2 What to document](#332-what-to-document)
  * [33.3 Diagram types](#333-diagram-types)
  * [33.4 Tools](#334-tools)
* [34. Command-Line Cheat Sheet](#34-command-line-cheat-sheet)
  * [34.1 Windows](#341-windows)
  * [34.2 Linux](#342-linux)
  * [34.3 macOS](#343-macos)
* [35. Study Plan and Revision Schedule](#35-study-plan-and-revision-schedule)
  * [35.1 4-week plan](#351-4-week-plan)
  * [35.2 Spaced repetition](#352-spaced-repetition)
  * [35.3 Active recall techniques](#353-active-recall-techniques)
  * [35.4 Mock interview schedule](#354-mock-interview-schedule)
* [36. What to Learn Next](#36-what-to-learn-next)

---

# 2. Computer Networking Foundations

## 2.1 What is a computer network?

A **computer network** is a group of connected devices that can exchange information and share resources.

Examples:
- A home Wi-Fi network connecting phones, laptops and a smart TV
- An office network connecting computers, printers and servers
- The internet, which connects many networks around the world

### Why do we need networks?

1. **Communication:** Send messages, emails, voice and video.
2. **Resource sharing:** Share printers, storage and internet access.
3. **Centralized services:** Use shared servers and applications.
4. **Collaboration:** Work on shared documents and systems.
5. **Remote access:** Reach services from another location.

### Network classifications by size

| Type | Full name | Coverage | Example |
|---|---|---|---|
| PAN | Personal Area Network | ~10 m | Bluetooth headset, phone tethering |
| LAN | Local Area Network | Building/campus | Home Wi-Fi, office Ethernet |
| MAN | Metropolitan Area Network | City | City-wide ISP network, cable TV |
| WAN | Wide Area Network | Country/global | Internet, MPLS, leased lines |
| CAN | Campus Area Network | Campus | University network |
| SAN | Storage Area Network | Data center | Fibre Channel, iSCSI storage |
| VPN | Virtual Private Network | Logical overlay | Remote worker to office |

### Simple picture

```mermaid
flowchart TD
    Internet((Internet))
    Router[Home router / Wi-Fi access point]
    Laptop[Laptop]
    Phone[Phone]
    TV[Smart TV]
    Printer[Printer]
    Internet --- Router
    Router --- Laptop
    Router --- Phone
    Router --- TV
    Router --- Printer
```

## 2.2 What is a packet?

When an application sends data, networking protocols package it into units that can be transmitted across a network. At the IP layer, the unit is called a **packet**.

A large message or file is generally carried in multiple packets or transport segments/datagrams.

### Data unit names by layer

| Layer | PDU name | Example protocol |
|---|---|---|
| Application | Data / message | HTTP, DNS |
| Transport | Segment (TCP) / Datagram (UDP) | TCP, UDP |
| Network | Packet | IP |
| Data Link | Frame | Ethernet, Wi-Fi |
| Physical | Bit | — |

Why divide data?
- Networks have limits on how much data can be carried in one unit (MTU).
- Smaller units can be forwarded independently.
- Lost data can sometimes be retransmitted without resending an entire file.
- Multiple users can share network capacity.

**Analogy:** Sending a large book by mail is easier if it is packed into several numbered boxes. The receiver can use the labels to put the contents in the right order.

### MTU (Maximum Transmission Unit)

- Ethernet MTU: typically **1500 bytes**.
- If a packet exceeds MTU, IP fragmentation occurs (IPv4) or the sender must fragment (IPv6).
- Path MTU Discovery (PMTUD) determines the smallest MTU along a path.
- **Jumbo frames:** up to 9000 bytes (data center, requires end-to-end support).

## 2.3 What is an IP address?

An **Internet Protocol (IP) address** is a logical address used to identify an interface on an IP network.

Two common versions:
- **IPv4:** 32 bits, commonly written as four decimal numbers, such as `192.168.1.10`.
- **IPv6:** 128 bits, written in hexadecimal groups, such as `2001:db8::10`.

An IP address helps packets get routed toward their destination.

Important:
- A device can have multiple IP addresses.
- Addresses can change.
- Private addresses are used inside local networks.
- Public addresses are used for internet-routable communication.
- NAT may allow multiple private-address devices to share a public IPv4 address.

### IPv4 address classes (historical)

| Class | First octet range | Default mask | Purpose |
|---|---|---|---|
| A | 1–126 | /8 | Large networks |
| B | 128–191 | /16 | Medium networks |
| C | 192–223 | /24 | Small networks |
| D | 224–239 | — | Multicast |
| E | 240–255 | — | Experimental |

Classful addressing is obsolete; CIDR replaced it.

### Special IPv4 addresses

| Address | Meaning |
|---|---|
| 0.0.0.0 | "This host" / default route |
| 127.0.0.1 | Loopback (localhost) |
| 169.254.x.x | Link-local (APIPA) when DHCP fails |
| 255.255.255.255 | Limited broadcast |
| 224.0.0.1 | All hosts on local segment |

## 2.4 Host, client and server

- **Host:** A device connected to a network that can send or receive network communication.
- **Client:** A program or device that requests a service.
- **Server:** A program or system that provides a service.

Example: A browser (client) requests a webpage from a web server.

```mermaid
sequenceDiagram
    participant C as Client (browser)
    participant S as Web server
    C->>S: Request webpage
    S-->>C: Return webpage data
```

A single computer can act as a client in one interaction and a server in another.

### Peer-to-peer vs client-server

| Model | Description | Example |
|---|---|---|
| Client-server | Central server provides service; clients request | Web, email, DNS |
| Peer-to-peer (P2P) | Nodes act as both client and server | BitTorrent, some VoIP |
| Hybrid | Mix of both | Skype (historically), blockchain |

## 2.5 What is an ISP?

An **Internet Service Provider (ISP)** is a company or organization that provides internet connectivity.

Examples of ISP technologies include fiber, cable, DSL and mobile broadband.

The ISP connects a customer's network to other networks and the wider internet.

### ISP tiers

| Tier | Role | Example |
|---|---|---|
| Tier 1 | Global backbone; peer with other Tier 1s without payment | AT&T, NTT, Level 3 (Lumen) |
| Tier 2 | Regional; pay Tier 1 for transit, peer with some | Many national ISPs |
| Tier 3 | Local; pay Tier 2 for transit | Local broadband providers |

### Last-mile technologies

| Technology | Typical speed | Medium |
|---|---|---|
| Fiber (FTTH) | 100 Mbps–10 Gbps | Optical fiber |
| Cable (DOCSIS) | 100 Mbps–1 Gbps | Coaxial copper |
| DSL | 1–100 Mbps | Telephone copper |
| 5G/LTE | 50 Mbps–1 Gbps | Radio |
| Satellite | 10–200 Mbps | Radio (geostationary/LEO) |

## 2.6 NIC, Ethernet and LAN port

A **Network Interface Card (NIC)** is the hardware or virtual interface that enables a device to connect to a network.

A NIC may support:
- Ethernet over copper cable
- Wi-Fi
- Fiber-optic networking
- Virtual networking

An **Ethernet port** is a physical connector used for wired Ethernet. A **LAN port** is a port intended for connection to a local area network.

The NIC handles link-level communication and physical transmission functions appropriate to its technology.

### NIC speed standards (Ethernet)

| Standard | Speed | Medium |
|---|---|---|
| 10BASE-T | 10 Mbps | Cat3+ copper |
| 100BASE-TX | 100 Mbps | Cat5 copper |
| 1000BASE-T | 1 Gbps | Cat5e+ copper |
| 10GBASE-T | 10 Gbps | Cat6a/7 copper |
| 25GBASE-T | 25 Gbps | Cat8 copper |
| 40/100GBASE | 40–100 Gbps | Fiber (SR/LR) |

### Duplex

- **Half-duplex:** Send or receive, not both (hubs, old Wi-Fi).
- **Full-duplex:** Send and receive simultaneously (modern switches).
- **Duplex mismatch:** One side full, one half → collisions, poor performance.

## 2.7 MAC address

A **Media Access Control (MAC) address** is a link-layer address used by technologies such as Ethernet and Wi-Fi to identify an interface on a local link.

A common Ethernet MAC address is 48 bits, often written like:

```text
AA:BB:CC:DD:EE:FF
```

### MAC address structure

- **OUI (Organizationally Unique Identifier):** First 24 bits — identifies the manufacturer.
- **NIC-specific:** Last 24 bits — assigned by the manufacturer.
- **I/G bit:** Least significant bit of first octet — unicast (0) vs multicast (1).
- **U/L bit:** Second least significant bit — globally unique (0) vs locally administered (1).

Key points:
- MAC addresses are used for local-link frame delivery.
- They are different from IP addresses.
- A MAC address can be changed or randomized in many devices.
- Routers normally replace the link-layer frame as packets move from one link to another.

### Special MAC addresses

| Address | Meaning |
|---|---|
| FF:FF:FF:FF:FF:FF | Broadcast |
| 01:00:5E:xx:xx:xx | IPv4 multicast (lower 23 bits) |
| 33:33:xx:xx:xx:xx | IPv6 multicast |

### IP versus MAC

| **IP address** | **MAC address** |
|---|---|
| Logical network-layer address | Link-layer address |
| Used for routing between networks | Used for delivery on a local link |
| IPv4 is 32 bits; IPv6 is 128 bits | Common Ethernet MAC is 48 bits |
| Can change as network attachment changes | Can be changed or randomized too |

---

# 3. Network Devices

## 3.1 Hub

A **hub** is a basic Layer 1 device. It repeats incoming electrical signals out of its other ports.

Characteristics:
- Does not learn MAC addresses.
- Does not make forwarding decisions based on destination.
- Shared bandwidth and collision domain in traditional Ethernet hubs.
- Mostly obsolete in modern networks.

### Collision domains

- A hub creates one collision domain for all ports.
- A switch creates one collision domain per port.
- More collision domains = fewer collisions = better performance.

## 3.2 Switch

A **network switch** commonly operates at Layer 2. It learns source MAC addresses and uses its MAC address table to forward known unicast Ethernet frames toward the appropriate port.

How it works:
1. A frame arrives on a port.
2. The switch reads the source MAC address.
3. It records which port that source is reachable through.
4. It checks the destination MAC address.
5. If known, it forwards the frame to the appropriate port.
6. If unknown, it may flood the frame within the VLAN (except the incoming port).

Benefits:
- Reduces unnecessary traffic compared with a hub.
- Supports simultaneous conversations on different ports.
- Helps build wired LANs.

### Switch forwarding modes

| Mode | Behavior | Latency | Error checking |
|---|---|---|---|
| Store-and-forward | Receive full frame, check CRC, then forward | Higher | Full |
| Cut-through | Forward as soon as destination MAC is read | Lowest | None |
| Fragment-free | Forward after first 64 bytes (collision window) | Low | Minimal |

### Spanning Tree Protocol (STP)

Prevents Layer 2 loops in redundant switch topologies.
- **Root bridge:** Elected by lowest bridge ID.
- **Port states:** Blocking, listening, learning, forwarding, disabled.
- **Convergence:** Typically 30–50 seconds (RSTP: ~1–2 seconds).
- **Variants:** STP (802.1D), RSTP (802.1w), MSTP (802.1s).

### Link aggregation (LACP / EtherChannel)

Bundles multiple physical links into one logical link:
- Increases bandwidth.
- Provides redundancy.
- Requires configuration on both ends.
- Uses LACP (802.3ad) or static (PAgP, mode on).

## 3.3 Router

A **router** connects different IP networks and forwards packets based on IP addressing and its routing table.

Example:
- Your home LAN may use `192.168.1.0/24`.
- Your ISP network is a different network.
- Your home router forwards traffic between them.

A router may also provide NAT, DHCP, firewall features and Wi-Fi when these functions are combined in one home device.

### Routing table basics

| Column | Meaning |
|---|---|
| Destination | Network or host |
| Mask/Prefix | How many bits identify the network |
| Next hop | Where to send the packet |
| Interface | Which local interface to use |
| Metric | Cost of the route |
| Administrative distance | Trustworthiness of the source |

### Longest prefix match

If multiple routes match a destination, the **most specific** (longest prefix) wins.
- 10.1.2.3 matches 10.0.0.0/8, 10.1.0.0/16, and 10.1.2.0/24 → /24 wins.

## 3.4 Modem

A **modem** is a device that adapts data to the signalling system used by an access network. The details depend on the technology (DSL, cable, etc.).

Modern fiber systems use optical network terminals or similar equipment; the term "modem" is not technically identical for every access technology.

### Modem types

| Type | Medium | Notes |
|---|---|---|
| DSL modem | Telephone copper | Uses frequencies above voice |
| Cable modem | Coaxial | DOCSIS standard |
| Fiber ONT | Optical fiber | Converts optical ↔ electrical |
| Cellular modem | Radio | LTE/5G |
| Dial-up modem | Telephone | Obsolete (56 kbps) |

## 3.5 Repeater

A **repeater** regenerates or retransmits a signal to extend the reach of a communication medium.

A Wi-Fi range extender/repeater receives wireless traffic and retransmits it. Performance depends on placement, radio conditions and design.

### Repeater vs extender vs mesh

| Device | How it works | Performance impact |
|---|---|---|
| Repeater | Receives and retransmits on same channel | Halves throughput |
| Extender | Similar to repeater; may use different channel | Varies |
| Mesh node | Dedicated backhaul; seamless roaming | Best (with wired or dedicated wireless backhaul) |

## 3.6 Wireless access point

A **wireless access point (AP)** allows Wi-Fi devices to connect to a wired network.

The AP bridges wireless clients onto the network. A home Wi-Fi router usually combines:
- Router
- Ethernet switch
- Wireless access point
- Often DHCP server and firewall functions

### AP modes

| Mode | Description |
|---|---|
| Infrastructure | Clients connect through AP (most common) |
| Ad-hoc | Peer-to-peer, no AP |
| Bridge | Connects two wired segments wirelessly |
| Repeater | Extends coverage |
| Mesh | Multiple APs cooperate |

### Device comparison

| **Device** | **Main job** | **Typical layer / role** |
|---|---|---|
| Hub | Repeats signals to ports | Physical / Layer 1 |
| Switch | Forwards LAN frames using MAC addresses | Data Link / Layer 2 |
| Router | Routes IP packets between networks | Network / Layer 3 |
| Modem | Adapts data to access-network signalling | Access technology dependent |
| Repeater | Regenerates/retransmits signals | Physical / Layer 1 |
| Access point | Connects Wi-Fi clients to a LAN | Wireless bridge / Layer 2 |

```mermaid
flowchart LR
    Internet((Internet)) --- Modem[ISP access device]
    Modem --- Router[Router]
    Router --- Switch[Ethernet switch]
    Switch --- PC1[Desktop]
    Switch --- PC2[Printer]
    Router --- AP[Wi-Fi access point]
    AP --- Phone[Phone]
    AP --- Laptop[Laptop]
```

---

# 4. Network Topologies

A **network topology** describes how network devices and links are arranged, physically or logically.

## 4.1 Bus topology

All devices share one main backbone cable.

Advantages:
- Simple and inexpensive for small legacy networks.
- Uses less cable than some arrangements.

Limitations:
- A backbone fault can affect the whole network.
- Troubleshooting can be difficult.
- Performance degrades as traffic and devices increase.
- Rare in modern LANs.

```mermaid
flowchart LR
    A[PC 1] --- B[PC 2] --- C[PC 3] --- D[PC 4]
```

## 4.2 Star topology

Every device connects to a central switch or hub.

Advantages:
- Easy to add and remove devices.
- A single endpoint cable failure usually affects only that endpoint.
- Easy to troubleshoot.

Limitation:
- Failure of the central device can affect all connected devices.

```mermaid
flowchart TD
    S((Switch))
    S --- A[PC 1]
    S --- B[PC 2]
    S --- C[PC 3]
    S --- D[Printer]
```

### Extended star (hierarchical)

Multiple star networks connected to a central core switch — the most common enterprise design.

```mermaid
flowchart TB
    Core((Core switch))
    Core --- D1((Distribution 1))
    Core --- D2((Distribution 2))
    D1 --- A1[Access switch 1]
    D1 --- A2[Access switch 2]
    D2 --- A3[Access switch 3]
    D2 --- A4[Access switch 4]
```

## 4.3 Ring topology

Each device connects to two neighbouring devices, forming a ring.

Advantages:
- Can provide orderly access in some ring technologies.

Limitations:
- A break can disrupt a basic single ring unless protection mechanisms exist.
- Less common in ordinary modern office Ethernet LANs.

```mermaid
flowchart LR
    A[Node A] --- B[Node B]
    B --- C[Node C]
    C --- D[Node D]
    D --- A
```

### Dual ring

Two counter-rotating rings provide redundancy. Used in FDDI, SONET/SDH, and some metro Ethernet designs.

## 4.4 Hybrid topology

A hybrid topology combines two or more topology types, such as star networks connected in a hierarchy.

## 4.5 Mesh topology

Devices or network nodes have multiple interconnections.

Advantages:
- Multiple paths can improve resilience.
- Can provide redundancy.

Limitations:
- More links and configuration complexity.
- Can be expensive.

```mermaid
flowchart TD
    A[Node A] --- B[Node B]
    A --- C[Node C]
    B --- C
    B --- D[Node D]
    C --- D
```

### Full mesh vs partial mesh

| Type | Connections | Formula | Example |
|---|---|---|---|
| Full mesh | Every node to every other | n(n−1)/2 | Small critical networks |
| Partial mesh | Some nodes interconnected | Varies | Internet backbone, WAN |

## 4.6 Wireless topology

Wireless devices communicate over radio links through an access point or directly in supported peer-to-peer modes.

Real-world Wi-Fi networks commonly use infrastructure mode, where clients connect through an AP.

### Wireless topologies

| Topology | Description |
|---|---|
| Infrastructure | Clients → AP → wired network |
| Ad-hoc (IBSS) | Clients communicate directly |
| Mesh (BSS) | APs interconnect wirelessly |
| Point-to-point | Two buildings connected by directional antenna |
| Point-to-multipoint | One hub to multiple sites |

---

# 5. OSI Model

## 5.1 What is the OSI model?

OSI means **Open Systems Interconnection**. It is a seven-layer reference model used to explain network communication and help organize troubleshooting.

The layers divide a complex process into smaller responsibilities.

```mermaid
flowchart TB
    L7["7. Application — network services for applications"]
    L6["6. Presentation — data format, encryption, compression"]
    L5["5. Session — manages communication sessions"]
    L4["4. Transport — process-to-process transport"]
    L3["3. Network — IP addressing and routing"]
    L2["2. Data Link — frames and local-link delivery"]
    L1["1. Physical — bits and signals"]
    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

### Mnemonics

- **Top to bottom:** All People Seem To Need Data Processing
- **Bottom to top:** Please Do Not Throw Sausage Pizza Away

## 5.2 Layer 7 — Application

Provides network services used by applications.

Examples:
- HTTP/HTTPS — web communication
- DNS — domain name information
- SMTP — sending email
- FTP — file transfer

The browser itself is an application; HTTP or HTTPS is a protocol it may use.

### Application layer protocols

| Protocol | Port | Purpose |
|---|---|---|
| HTTP | 80 | Web (plaintext) |
| HTTPS | 443 | Web (TLS) |
| FTP | 20/21 | File transfer |
| SFTP | 22 | Secure file transfer (over SSH) |
| SMTP | 25 | Send email |
| IMAP | 143 | Receive email (sync) |
| POP3 | 110 | Receive email (download) |
| DNS | 53 | Name resolution |
| DHCP | 67/68 | IP configuration |
| SNMP | 161/162 | Network management |
| Telnet | 23 | Remote terminal (insecure) |
| SSH | 22 | Secure remote terminal |
| RDP | 3389 | Remote desktop |

## 5.3 Layer 6 — Presentation

Concerned with how data is represented and transformed.

Commonly associated functions:
- Data encoding/translation
- Encryption and decryption
- Compression and decompression

In real TCP/IP systems these functions are often implemented within application protocols and libraries rather than a distinct OSI layer.

### Examples

- **Encoding:** ASCII, Unicode, UTF-8, MIME (email attachments).
- **Encryption:** TLS, SSH (though TLS is often described as sitting between L4 and L7).
- **Compression:** gzip, deflate, Brotli.

## 5.4 Layer 5 — Session

Conceptually manages communication sessions:
- Establishing a session
- Maintaining and coordinating it
- Ending a session
- Checkpointing in some systems

Authentication and authorization are not exclusively Session Layer functions; they can occur at multiple layers and in application systems.

### Session layer examples

- **RPC** (Remote Procedure Call)
- **NetBIOS** session service
- **PPTP** (Point-to-Point Tunneling Protocol)
- **SOCKS** proxy (partially)

## 5.5 Layer 4 — Transport

Provides communication between application endpoints on different hosts.

Important functions:
- Segmentation and reassembly
- Port numbers
- Multiplexing applications
- Flow control and error recovery (depending on protocol)

TCP and UDP are major transport protocols.

### Port ranges

| Range | Name | Notes |
|---|---|---|
| 0–1023 | Well-known | Assigned by IANA; require privileges |
| 1024–49151 | Registered | Assigned by IANA on request |
| 49152–65535 | Dynamic/private | Ephemeral ports |

## 5.6 Layer 3 — Network

Handles logical addressing and packet forwarding across networks.

Important concepts:
- IP addresses
- Routing
- Packet forwarding
- Path selection

IPv4 and IPv6 operate at this layer.

### Network layer protocols

| Protocol | Purpose |
|---|---|
| IPv4 | Logical addressing |
| IPv6 | Logical addressing (next gen) |
| ICMP | Error reporting, ping |
| ICMPv6 | Error reporting, NDP |
| IPsec | Security at IP layer |
| OSPF | Routing (link-state) |
| BGP | Routing (path-vector) |
| RIP | Routing (distance-vector) |

## 5.7 Layer 2 — Data Link

Handles delivery over a local link.

Functions can include:
- Framing
- MAC addressing
- Media access
- Error detection
- Link-level flow or retransmission mechanisms in some technologies

Ethernet and Wi-Fi include data-link functions.

### Data link sublayers

| Sublayer | Purpose |
|---|---|
| LLC (Logical Link Control) | Identifies network-layer protocol, flow control |
| MAC (Media Access Control) | Addressing, media access (CSMA/CD, CSMA/CA) |

### Data link protocols

| Protocol | Notes |
|---|---|
| Ethernet (802.3) | Wired LAN |
| Wi-Fi (802.11) | Wireless LAN |
| PPP | Point-to-point (dial-up, DSL) |
| HDLC | WAN serial |
| Frame Relay | Legacy WAN |
| ATM | Legacy cell-based |

## 5.8 Layer 1 — Physical

Transmits bits using signals over a medium.

Examples:
- Electrical signals on copper
- Light pulses in fiber
- Radio waves in wireless networks

### Physical media

| Medium | Speed | Distance | Notes |
|---|---|---|---|
| Cat5e UTP | 1 Gbps | 100 m | Common LAN |
| Cat6 UTP | 10 Gbps | 55 m | Better crosstalk |
| Cat6a UTP | 10 Gbps | 100 m | Shielded or unshielded |
| Cat7/8 | 10–40 Gbps | 30–100 m | Shielded, data center |
| Multimode fiber | 10–100 Gbps | 300–500 m | Short reach |
| Single-mode fiber | 10–400 Gbps | km+ | Long reach |
| Coaxial | Varies | Varies | Cable TV, DOCSIS |

### Easy way to remember lower layers

- Network: Which IP destination / next hop?
- Data Link: Which device on this local link?
- Physical: How are bits signalled?

---

# 6. TCP/IP Model

## 6.1 What is TCP/IP?

TCP/IP is the protocol architecture used for communication across the internet and many private networks.

The classic TCP/IP model has four layers. A common teaching model separates the bottom layer into Data Link and Physical, giving five layers.

## 6.2 Four-layer and five-layer versions

| **Four-layer TCP/IP** | **Five-layer teaching model** |
|---|---|
| Application | Application |
| Transport | Transport |
| Internet | Network |
| Network Access | Data Link + Physical |

## 6.3 OSI versus TCP/IP

| **OSI** | **TCP/IP teaching model** |
|---|---|
| Seven layers | Commonly four or five layers |
| Reference model | Protocol architecture |
| Useful for teaching and troubleshooting | Maps more closely to deployed Internet protocols |

The OSI model remains useful even though practical networks use TCP/IP protocols.

### Mapping table

| OSI layer | TCP/IP layer | Protocols |
|---|---|---|
| Application | Application | HTTP, DNS, SMTP, FTP, SSH |
| Presentation | Application | TLS, MIME, compression |
| Session | Application | RPC, sockets (partially) |
| Transport | Transport | TCP, UDP, QUIC |
| Network | Internet | IP, ICMP, routing protocols |
| Data Link | Network Access | Ethernet, Wi-Fi, ARP |
| Physical | Network Access | Cables, signals |

## 6.4 Encapsulation and decapsulation

When data is sent, each layer adds its own control information. This is **encapsulation**. The receiving device removes and interprets those headers in reverse order; this is **decapsulation**.

```mermaid
flowchart TB
    A[Application data]
    B[Transport segment / UDP datagram]
    C[IP packet]
    D[Link-layer frame]
    E[Bits on medium]
    A --> B --> C --> D --> E
```

At the receiver, the sequence is reversed.

### Encapsulation details

| Layer | Adds | Unit name |
|---|---|---|
| Application | Payload | Data |
| Transport | TCP/UDP header (ports, seq, flags) | Segment / Datagram |
| Network | IP header (src/dst IP, TTL, protocol) | Packet |
| Data Link | Frame header (src/dst MAC) + trailer (FCS) | Frame |
| Physical | Preamble, SFD, encoding | Bits |

---

# 7. DHCP, ARP and DNS

## 7.1 DHCP

**Dynamic Host Configuration Protocol** automatically supplies network configuration to clients.

It can provide:
- IP address
- Subnet mask or prefix
- Default gateway
- DNS server addresses
- Lease duration

Why it matters: manually configuring every device in a large network is inefficient and error-prone.

### DHCP client and server

- **Client:** The device requesting configuration.
- **Server:** The service that offers and assigns configuration.

A home router commonly runs a DHCP server.

### DHCP message types

| Message | Direction | Purpose |
|---|---|---|
| DISCOVER | Client → broadcast | Find DHCP servers |
| OFFER | Server → client | Propose an address |
| REQUEST | Client → broadcast | Request the offered address |
| ACK | Server → client | Confirm the lease |
| NAK | Server → client | Reject the request |
| RELEASE | Client → server | Release the address |
| INFORM | Client → server | Request additional config (no address) |
| DECLINE | Client → server | Address conflict detected |

### DHCP relay

In large networks, a central DHCP server may serve multiple subnets via a **DHCP relay agent** (usually the router), which forwards DHCP messages between subnets.

## 7.2 DORA process

DORA describes the common four-step DHCPv4 initial lease process.

```mermaid
sequenceDiagram
    participant C as DHCP client
    participant S as DHCP server
    C->>S: 1. DHCPDISCOVER
    S-->>C: 2. DHCPOFFER
    C->>S: 3. DHCPREQUEST
    S-->>C: 4. DHCPACK
```

1. **Discover:** Client searches for DHCP servers.
2. **Offer:** Server offers an address and configuration.
3. **Request:** Client requests the offered configuration.
4. **Acknowledgement:** Server confirms the lease.

DORA is not the only DHCP message sequence; renewal and other cases can differ.

### Lease renewal (T1 and T2)

- **T1 (50% of lease):** Client tries to renew with the original server (unicast REQUEST).
- **T2 (87.5% of lease):** Client broadcasts to any server.
- **Lease expiry:** Client must stop using the address.

## 7.3 ARP

**Address Resolution Protocol** finds the MAC address associated with a local IPv4 address.

Example:
- Computer A knows that the destination on its local network is `192.168.1.20`.
- It needs the corresponding MAC address to create an Ethernet frame.
- It checks its ARP cache.
- If no mapping is available, it broadcasts an ARP request.
- The matching device replies with its MAC address.
- The mapping may be cached.

```mermaid
sequenceDiagram
    participant A as Computer A
    participant LAN as Local network
    participant B as Computer B
    A->>LAN: ARP Request: Who has 192.168.1.20?
    LAN->>B: Broadcast request
    B-->>A: ARP Reply: 192.168.1.20 is at AA:BB:CC:DD:EE:FF
```

Important:
- ARP is for IPv4 local-link resolution.
- IPv6 uses Neighbor Discovery Protocol (NDP), not ARP.

### ARP variants

| Variant | Purpose |
|---|---|
| ARP | Standard IPv4 resolution |
| RARP | Reverse ARP (obsolete; MAC → IP) |
| Proxy ARP | Router answers on behalf of another host |
| Gratuitous ARP | Unsolicited ARP (used for IP conflict detection, failover) |
| Inverse ARP | Frame Relay / ATM mapping |

### ARP cache

- Stores IP-to-MAC mappings.
- Entries expire (typically 2–20 minutes).
- View: `arp -a` (Windows), `ip neigh` (Linux), `arp -an` (macOS).
- Clear: `arp -d *` (Windows), `ip neigh flush all` (Linux).

### ARP spoofing / poisoning

An attacker sends fake ARP replies to associate their MAC with another host's IP, enabling MITM.
- **Mitigation:** Dynamic ARP Inspection (DAI), static ARP entries, port security.

## 7.4 DNS

**Domain Name System** translates domain names into IP addresses and provides other records.

Why needed: people remember names such as `example.com` more easily than numerical addresses.

Basic lookup:
1. User enters a domain.
2. Device checks relevant caches.
3. A DNS resolver is queried if needed.
4. The resolver obtains the answer.
5. The answer is returned to the client.
6. The client can connect to the destination.

### DNS hierarchy

```mermaid
flowchart TB
    Root[Root servers .]
    TLD[TLD servers .com .org .net]
    Auth[Authoritative servers example.com]
    Resolver[Recursive resolver]
    Client[Client]
    Client --> Resolver
    Resolver --> Root
    Resolver --> TLD
    Resolver --> Auth
```

### DNS record types

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another name |
| MX | Mail exchanger |
| NS | Name server |
| TXT | Text (SPF, DKIM, verification) |
| SOA | Start of authority |
| PTR | Reverse lookup (IP → name) |
| SRV | Service location |
| CAA | Certificate Authority Authorization |

### DNS query types

| Type | Behavior |
|---|---|
| Recursive | Resolver does all the work; returns final answer |
| Iterative | Server returns referral; client asks next server |
| Forward | Resolver forwards to another resolver |

### DNS caching and TTL

- Each record has a **TTL** (time to live) in seconds.
- Caches at OS, resolver, and browser levels.
- Lower TTL = faster propagation but more queries.
- Higher TTL = fewer queries but slower changes.

### DNS security

| Threat | Mitigation |
|---|---|
| Spoofing / cache poisoning | DNSSEC |
| Eavesdropping | DNS over HTTPS (DoH), DNS over TLS (DoT) |
| DDoS on DNS | Anycast, rate limiting |
| Tunneling (data exfil) | DNS monitoring, filtering |

DNS does not assign a device's IP address; DHCP commonly provides that configuration.

---

# 8. TCP — Transmission Control Protocol

## 8.1 What is TCP?

TCP is a connection-oriented transport protocol that provides a reliable, ordered byte stream between endpoints, while the connection remains usable.

TCP includes:
- Sequence numbers
- Acknowledgements
- Retransmission
- Error detection
- Flow control
- Congestion control

Typical uses include web connections (HTTP/1.1 and HTTP/2 over TCP), file transfers and many application protocols.

### TCP header fields (20 bytes minimum)

| Field | Size | Purpose |
|---|---|---|
| Source port | 16 bits | Sending port |
| Destination port | 16 bits | Receiving port |
| Sequence number | 32 bits | Byte position of first data byte |
| Acknowledgement number | 32 bits | Next expected byte |
| Data offset | 4 bits | Header length in 32-bit words |
| Reserved | 3 bits | Reserved |
| Flags | 9 bits | NS, CWR, ECE, URG, ACK, PSH, RST, SYN, FIN |
| Window size | 16 bits | Receive window |
| Checksum | 16 bits | Error detection |
| Urgent pointer | 16 bits | Urgent data offset |
| Options | 0–40 bytes | MSS, window scale, SACK, timestamps |
| Data | Variable | Payload |

## 8.2 Sequence numbers

TCP sequence numbers identify byte positions in the stream.

If a segment carries bytes beginning at sequence number 1000, and it carries 500 bytes, the next byte position is 1500.

Sequence numbers help the receiver:
- Place data in the correct order
- Detect missing data
- Recognize retransmitted data

They represent byte positions, not simply packet counts.

### Initial sequence number (ISN)

- Chosen randomly at connection start (security).
- SYN consumes one sequence number.
- Each direction has its own ISN.

## 8.3 Acknowledgement numbers

TCP acknowledgements are commonly cumulative.

If the receiver has received all bytes up to 2009, it may acknowledge 2010, meaning "the next byte I expect is 2010."

### Delayed ACK

- Receiver may delay ACKs up to ~200 ms to batch them.
- Can interact poorly with Nagle's algorithm (delays).

### Selective ACK (SACK)

- Allows receiver to acknowledge non-contiguous blocks.
- Improves recovery from multiple losses.

## 8.4 TCP header length / Data Offset

The Data Offset field tells the receiver where the TCP payload begins.

- Minimum TCP header: 20 bytes
- Maximum TCP header: 60 bytes
- The value is in 32-bit words (4-byte units)

Example: Data Offset 5 means `5 × 4 = 20` bytes.

## 8.5 Reserved bits

Reserved bits are set aside for defined or future protocol use. Their interpretation depends on the TCP specification and extensions.

### Modern flag usage

| Flag | Use |
|---|---|
| NS | ECN nonce (rarely used) |
| CWR | Congestion window reduced (ECN) |
| ECE | ECN-Echo (ECN negotiation) |

## 8.6 TCP control flags

| **Flag** | **Meaning** | **Purpose** |
|---|---|---|
| SYN | Synchronize | Starts connection establishment |
| ACK | Acknowledgement | Indicates acknowledgement field is valid |
| FIN | Finish | Graceful connection close |
| RST | Reset | Aborts/resets a connection |
| PSH | Push | Requests prompt delivery to application |
| URG | Urgent | Indicates urgent pointer is meaningful |

### Three-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S-->>C: SYN + ACK
    C->>S: ACK
    Note over C,S: TCP connection established
```

The handshake synchronizes connection state and initial sequence numbers.

### Connection termination

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: FIN
    S-->>C: ACK
    S-->>C: FIN
    C->>S: ACK
    Note over C,S: Connection closed
```

### TCP states

| State | Meaning |
|---|---|
| LISTEN | Waiting for connection |
| SYN_SENT | SYN sent |
| SYN_RECEIVED | SYN received, SYN-ACK sent |
| ESTABLISHED | Connection open |
| FIN_WAIT_1 | FIN sent |
| FIN_WAIT_2 | ACK received, waiting for peer FIN |
| CLOSE_WAIT | Peer FIN received, local app hasn't closed |
| LAST_ACK | Local FIN sent after CLOSE_WAIT |
| TIME_WAIT | Waiting 2×MSL after final ACK |
| CLOSED | Connection closed |

## 8.7 Window size and flow control

The TCP receive window tells the sender how much additional data the receiver is prepared to accept.

It helps prevent a fast sender from overwhelming a slower receiver.

Window scaling can extend the effective window beyond the basic 16-bit field when negotiated.

### Zero window

- Receiver advertises window = 0 → sender pauses.
- Sender periodically probes with small packets.
- When buffer frees, receiver sends window update.

### Window scaling

- Option negotiated during handshake.
- Scale factor up to 14 → window up to 2^30 bytes (~1 GB).

## 8.8 Checksum

The TCP checksum helps detect corruption in the TCP header and data. It also includes an IP pseudo-header in its calculation.

It detects errors; it does not encrypt or authenticate the data against a malicious attacker.

## 8.9 Urgent pointer and options

The Urgent Pointer is meaningful when the URG flag is set. TCP options can add capabilities such as Maximum Segment Size (MSS), window scaling, timestamps and selective acknowledgements.

### Common TCP options

| Option | Purpose |
|---|---|
| MSS | Maximum Segment Size (usually MTU − 40) |
| Window Scale | Multiplies window field |
| SACK Permitted | Enables selective ACK |
| SACK | Reports received blocks |
| Timestamps | RTT measurement, PAWS |

### TCP congestion control

| Algorithm | Approach |
|---|---|
| Tahoe | Slow start, congestion avoidance, fast retransmit |
| Reno | Adds fast recovery |
| NewReno | Improves fast recovery |
| CUBIC | Default on Linux; better for high BDP |
| BBR | Model-based (Google); good for lossy links |

---

# 9. UDP — User Datagram Protocol

## 9.1 What is UDP?

UDP is a connectionless transport protocol. It sends datagrams without built-in acknowledgements, retransmissions or guaranteed ordering.

It has low protocol overhead and is useful when applications value low latency or implement their own recovery.

Examples:
- DNS queries
- Voice/video real-time communication
- Online games
- QUIC transport (used by HTTP/3) runs over UDP

UDP is not automatically "bad" or unusable for reliable applications. An application can implement reliability above UDP if needed.

### UDP use cases

| Use case | Why UDP |
|---|---|
| DNS | Single request/response; retry at app layer |
| VoIP / video | Low latency > reliability; loss tolerable |
| Online gaming | Low latency critical |
| DHCP | Broadcast; simple request/response |
| SNMP | Simple queries |
| TFTP | Simple file transfer |
| QUIC (HTTP/3) | Reliability built into QUIC |
| Streaming | Some loss acceptable |

## 9.2 UDP header

The UDP header has four fields, each 16 bits (2 bytes).

| **Field** | **Size** | **Purpose** |
|---|---|---|
| Source port | 16 bits | Sending endpoint port |
| Destination port | 16 bits | Receiving endpoint port |
| Length | 16 bits | Header plus data length |
| Checksum | 16 bits | Error detection |

Total header size:

`4 × 2 bytes = 8 bytes`

### UDP checksum

- Optional in IPv4 (0 = not computed), mandatory in IPv6.
- Covers pseudo-header + UDP header + data.
- Weak compared to TCP (same algorithm, but no retransmission).

## 9.3 TCP versus UDP

| **Feature** | **TCP** | **UDP** |
|---|---|---|
| Communication style | Connection-oriented | Connectionless |
| Data model | Byte stream | Datagrams |
| Built-in ordered delivery | Yes | No |
| Built-in retransmission | Yes | No |
| Header size | Minimum 20 bytes | 8 bytes |
| Typical priority | Reliability and order | Low overhead / low latency |
| Flow control | Yes (window) | No |
| Congestion control | Yes | No (unless app adds) |
| Use cases | Web, email, file transfer | DNS, VoIP, gaming, streaming |

### QUIC (HTTP/3)

- Runs over UDP.
- Built-in reliability, ordering, congestion control.
- Faster handshake (0-RTT/1-RTT).
- Multiplexing without head-of-line blocking.
- Encrypted by default (TLS 1.3 integrated).

---

# 10. Firewalls and Practical Windows Commands

## 10.1 What is a firewall?

A **firewall** monitors and controls network traffic according to security rules. It sits between zones of different trust levels or on a host.

Examples:
- Permit approved web traffic.
- Block unwanted inbound connections.
- Restrict access to selected services.
- Allow connections only from trusted networks.

### What a firewall can match on

| Layer | Match criteria | Example |
|---|---|---|
| L3 (Network) | Source/destination IP | Block all traffic from 10.0.0.0/8 |
| L4 (Transport) | Port and protocol | Allow TCP/443, block TCP/23 |
| L7 (Application) | Application/protocol content | Block HTTP POST to a specific domain (NGFW only) |
| State | Connection tracking | Allow return traffic for outbound sessions |
| User/Identity | User or group (NGFW) | Allow only "finance" group to reach a server |

A firewall is not complete security by itself. It should be combined with patching, endpoint protection, authentication, encryption, logging and monitoring.

### Firewall deployment types

| Type | Description |
|---|---|
| Host-based | Runs on endpoint (Windows Firewall, iptables) |
| Network-based | Protects network segments (perimeter firewall) |
| Virtual | Runs in VM/cloud (security groups) |
| Cloud-native | AWS Security Groups, Azure NSG, GCP firewall rules |
| WAF | Web Application Firewall (L7 HTTP) |

## 10.2 The four firewall types

### i. Stateless (packet-filtering) firewall

**How it works:** Examines each packet **in isolation**. It has no memory of previous packets. Rules are static: match on source IP, destination IP, source port, destination port, protocol.

**Example rule set:**
- Allow inbound TCP/80 to 192.168.1.10
- Allow inbound TCP/443 to 192.168.1.10
- Deny everything else

**Strengths:**
- Very fast (no state table)
- Simple to configure and audit
- Low resource usage

**Weaknesses:**
- **No connection context.** If you allow outbound TCP/80, the return traffic must also be explicitly allowed — you must write a mirror rule.
- **Vulnerable to spoofing.** An attacker can craft packets with a trusted source IP.
- **Cannot handle dynamic protocols** (FTP active mode, SIP, etc.) that open unpredictable ports.
- No awareness of whether a packet is part of an established session.

**Real-world use:** ACLs on routers, some cloud security groups, first-line filtering.

### ii. Stateful firewall

**How it works:** Maintains a **state table** (connection table) that tracks every active session. When a packet arrives, the firewall checks:
1. Is this packet part of an existing, allowed session? → Allow.
2. Is this a new session? → Check the rule set; if allowed, create a state entry.
3. Otherwise → Drop.

**The state table typically records:**
- Source IP, destination IP
- Source port, destination port
- Protocol
- Connection state (NEW, ESTABLISHED, RELATED, INVALID)
- Sequence numbers (sometimes)
- Timeout

**Strengths:**
- **Automatic return-traffic handling.** Once an outbound session is allowed, return packets are permitted without a mirror rule.
- **Better spoofing resistance.** A spoofed packet won't match an existing state entry.
- **Handles dynamic protocols** via application-layer gateways (ALGs).
- More secure than stateless with less rule complexity.

**Weaknesses:**
- **State table exhaustion** — a flood of new connections can fill the table (a DoS vector).
- **Does not inspect payload.** It knows a TCP/80 connection exists but not whether the HTTP request contains an attack.
- **Encrypted traffic** (HTTPS) can't be inspected at L7 without decryption.

**Real-world use:** The standard for most network firewalls today (iptables/nftables with conntrack, pfSense, most home routers, AWS security groups).

### iii. Third-generation (application-layer) firewall

**How it works:** Goes beyond L3/L4 and understands **application protocols**. It can parse HTTP, FTP, DNS, SMTP, etc., and make decisions based on application context.

**What it can do that stateful can't:**
- Block specific HTTP methods (e.g., allow GET but block POST).
- Block specific URLs or domains.
- Detect malformed protocol headers.
- Enforce protocol conformance (e.g., reject non-RFC-compliant SMTP).
- Allow/block specific FTP commands.
- Inspect DNS query types.

**Strengths:**
- **Application-aware filtering.** Can block attacks that use allowed ports (e.g., SQL injection over TCP/80).
- **Protocol anomaly detection.** Flags traffic that doesn't conform to the protocol.
- **Granular policy.** "Allow HTTP GET to example.com but block POST."

**Weaknesses:**
- **Higher processing cost** — must parse and understand payloads.
- **Encrypted traffic** requires decryption (TLS interception) to inspect, which raises privacy and certificate-management issues.
- **Protocol updates** — new application protocols require firewall updates.
- **Evasion** — attackers can encode attacks to bypass parsers.

**Real-world use:** Web application firewalls (WAFs), proxy firewalls, some enterprise firewalls with application control.

### iv. NGFW — Next-generation firewall

**How it works:** Integrates **all of the above** plus additional security functions into one platform:

| Component | Function |
|---|---|
| Stateful inspection | Connection tracking |
| Deep Packet Inspection (DPI) | Payload analysis |
| Application awareness | Identify and control apps (e.g., "allow Teams, block BitTorrent") |
| **IDS** | Detect and alert on threats |
| **IPS** | Detect and block threats inline |
| Threat intelligence | Real-time feeds of known malicious IPs/domains |
| User/identity awareness | Policy by user or group (via AD/LDAP integration) |
| SSL/TLS decryption | Inspect encrypted traffic (with policy) |
| URL filtering | Category-based web control |
| Sandboxing | Detonate suspicious files in isolation |
| Logging & analytics | Centralized visibility |

**Strengths:**
- **Integrated defense** — one box replaces several point products.
- **Context-aware policy** — decisions based on user + app + content + threat intel, not just IP/port.
- **Real-time threat blocking** via IPS and threat feeds.
- **Visibility** — detailed logs and dashboards.

**Weaknesses:**
- **Expensive** — licensing, hardware, and operational cost.
- **Complex** — requires skilled staff to tune rules and interpret alerts.
- **Performance** — DPI and SSL decryption are CPU-intensive.
- **Single point of failure** — if the NGFW fails, the network may go down (unless HA is configured).
- **False positives** — aggressive IPS rules can block legitimate traffic.

**Real-world use:** Enterprise perimeter, data-center segmentation, branch-office consolidation. Examples: Palo Alto Networks, Fortinet FortiGate, Cisco Firepower, Check Point.

### IDS vs. IPS (inside NGFW)

| Dimension | **IDS** (Intrusion Detection System) | **IPS** (Intrusion Prevention System) |
|---|---|---|
| Full name | Intrusion Detection System | Intrusion Prevention System |
| Mode | **Passive** — receives a copy of traffic (span port, TAP) | **Inline** — traffic flows through it |
| Action | **Detects and alerts** | **Detects and blocks** (drops packets) |
| Latency impact | None (out-of-band) | Adds latency (in-path) |
| Risk | Cannot stop an attack; only notifies | Can stop an attack, but a false positive can block legitimate traffic |
| Placement | Mirrored traffic or span port | Directly in the traffic path |
| Typical tools | Snort (IDS mode), Suricata (IDS mode), Zeek | Snort (IPS mode), Suricata (IPS mode), NGFW IPS modules |

**Key idea:** A firewall controls *who can talk to whom*; an IPS controls *what they are allowed to say*. NGFWs merge both.

### Firewall type summary

| Type | Layer awareness | Stateful? | Payload inspection? | Typical use |
|---|---|---|---|---|
| Stateless | L3/L4 | No | No | Router ACLs, basic filtering |
| Stateful | L3/L4 + state | Yes | No | Most network firewalls |
| Third-generation | L3–L7 | Yes | Yes (protocol-aware) | WAFs, proxy firewalls |
| NGFW | L3–L7 + identity + threat intel | Yes | Yes (DPI + IPS) | Enterprise perimeter |

## 10.3 Windows PowerShell commands

### Display IP configuration

```powershell
ipconfig /all
```

Shows interface addresses, MAC addresses, gateways, DNS servers and other configuration.

### Get-NetIPConfiguration

```powershell
Get-NetIPConfiguration
```

Displays IP configuration for network interfaces.

### Test-NetConnection

```powershell
Test-NetConnection google.com
```

Tests network connectivity to a remote destination.

Test a TCP port:

```powershell
Test-NetConnection google.com -Port 443
```

`TcpTestSucceeded: True` means the TCP connection test succeeded. `False` means it did not; possible causes include a closed port, firewall, routing problem or unavailable server.

### Resolve-DnsName

```powershell
Resolve-DnsName google.com
```

Performs a DNS lookup.

Request IPv4 A record:

```powershell
Resolve-DnsName google.com -Type A
```

Request IPv6 AAAA record:

```powershell
Resolve-DnsName google.com -Type AAAA
```

### nslookup

```powershell
nslookup google.com
```

A basic DNS query tool available on Windows and many other systems.

### arp

```powershell
arp -a
```

Displays the current ARP cache — the IP-to-MAC mappings the device has learned.

---

# 11. Cryptography

## 11.1 What is cryptography?

Cryptography is the use of mathematical techniques to protect information and communication.

It supports goals such as:
- Confidentiality
- Integrity
- Authentication
- Non-repudiation (in suitable digital-signature systems)

Examples:
- Online banking
- Secure websites
- Encrypted messaging
- Secure file storage
- Digital signatures

## 11.2 Basic terms

| **Term** | **Meaning** |
|---|---|
| Plaintext | Original readable information |
| Encryption | Transforming plaintext into protected ciphertext |
| Ciphertext | Encrypted output |
| Decryption | Recovering plaintext using the appropriate key |
| Algorithm / cipher | Mathematical procedure used |
| Key | Value controlling the cryptographic operation |

```mermaid
flowchart LR
    P[Plaintext] --> E[Encryption + key]
    E --> C[Ciphertext]
    C --> D[Decryption + appropriate key]
    D --> R[Recovered plaintext]
```

## 11.3 Symmetric encryption

Symmetric encryption uses the same secret key (or a directly related shared secret) for encryption and decryption.

Analogy: one shared key locks and unlocks a lock.

Advantages:
- Fast
- Efficient for large amounts of data

Challenge:
- The communicating parties must establish and protect the shared secret key.

### Caesar cipher example

The Caesar cipher shifts letters by a fixed number.

With a shift of 2:

| **Plaintext** | **Ciphertext** |
|---|---|
| H | J |
| E | G |
| L | N |
| L | N |
| O | Q |

`HELLO` becomes `JGNNQ`.

The receiver shifts letters backward by 2 to recover `HELLO`.

This is a historical teaching example, not secure modern encryption.

### Modern symmetric algorithms

- **AES:** Widely used modern block cipher.
- **Blowfish:** Older symmetric block cipher.
- **3DES:** Legacy algorithm; not recommended for new systems.
- **Twofish:** Symmetric block cipher.

AES has 128-, 192- and 256-bit key sizes.

### Block vs stream ciphers

| Type | How it works | Example |
|---|---|---|
| Block cipher | Encrypts fixed-size blocks | AES, DES, Twofish |
| Stream cipher | Encrypts byte-by-byte | RC4 (broken), ChaCha20 |

### Modes of operation

| Mode | Notes |
|---|---|
| ECB | Insecure (identical plaintext → identical ciphertext) |
| CBC | Chaining; needs IV; vulnerable without MAC |
| CTR | Turns block cipher into stream; needs unique nonce |
| GCM | AEAD (encryption + authentication); recommended |
| ChaCha20-Poly1305 | AEAD; fast in software |

## 11.4 Diffie–Hellman key agreement

Diffie–Hellman allows two parties to establish a shared secret over a channel where an observer may see the exchanged public values.

It is a **key-agreement method**, not an encryption algorithm. It must be authenticated appropriately to prevent a man-in-the-middle attack.

### Simplified example

1. Alice and Bob agree on public parameters (p, g).
2. Alice picks private a, sends A = g^a mod p.
3. Bob picks private b, sends B = g^b mod p.
4. Both compute shared secret: A^b = B^a = g^(ab) mod p.
5. An observer sees A and B but cannot compute g^(ab) (discrete log problem).

### ECDHE

Elliptic-curve Diffie–Hellman Ephemeral — used in TLS 1.3.
- Smaller keys for same security.
- Ephemeral = new key per session (forward secrecy).

## 11.5 Asymmetric encryption

Asymmetric cryptography uses a mathematically related key pair:
- **Public key:** Can be shared.
- **Private key:** Must be kept secret.

For public-key encryption:
1. Receiver creates a public/private key pair.
2. Receiver shares the public key.
3. Sender encrypts using the receiver's public key.
4. Receiver decrypts using the private key.

RSA is a well-known asymmetric algorithm.

Important: Digital signatures are a different use of asymmetric cryptography. A private key creates a signature and the corresponding public key verifies it.

### Digital signatures

1. Sender hashes the message.
2. Sender encrypts the hash with their **private key** → signature.
3. Receiver decrypts the signature with the sender's **public key** → hash.
4. Receiver hashes the message and compares.
5. If match, signature is valid (authenticity + integrity).

### Asymmetric algorithm families

| Family | Based on | Notes |
|---|---|---|
| RSA | Integer factorization | Widely used; large keys |
| ECC (ECDSA, ECDH) | Elliptic curve discrete log | Smaller keys, faster |
| DSA | Discrete log | Legacy |
| EdDSA (Ed25519) | Twisted Edwards curve | Modern, fast, secure |

## 11.6 Symmetric versus asymmetric

| **Symmetric** | **Asymmetric** |
|---|---|
| Shared secret key | Public/private key pair |
| Generally faster | Generally slower |
| Good for bulk data encryption | Useful for authentication, signatures and key establishment |
| Example: AES | Example: RSA |

Modern secure protocols commonly combine both. For example, HTTPS uses authentication and key-establishment mechanisms, then efficient symmetric authenticated encryption for application data.

## 11.7 Algorithms mentioned in the video

| **Algorithm** | **Type** | **Modern context** |
|---|---|---|
| AES | Symmetric | Widely used |
| RSA | Asymmetric | Still used in some systems; configuration matters |
| DES | Symmetric | Obsolete / insecure |
| 3DES | Symmetric | Legacy; avoid for new systems |
| Blowfish | Symmetric | Older design |
| Twofish | Symmetric | Alternative block cipher |

### Hash functions

| Hash | Output | Status |
|---|---|---|
| MD5 | 128 bits | Broken (collisions) |
| SHA-1 | 160 bits | Deprecated |
| SHA-256 | 256 bits | Secure, widely used |
| SHA-3 | Variable | Modern alternative |

**Hashing ≠ encryption:** hashes are one-way; used for integrity, password storage (with salt), and signatures.

---

# 12. Conceptual Connections — How Everything Works Together

## 12.1 How the concepts link

| Concept | Connects to | Because... |
|---|---|---|
| IP address | ARP, routing, NAT | ARP resolves IP→MAC locally; routers forward by IP |
| MAC address | Switch, ARP, Ethernet frame | Switches forward frames by MAC on the local link |
| DHCP | IP address, gateway, DNS | DHCP supplies the configuration that makes everything else possible |
| DNS | IP address, TCP/UDP | DNS returns an IP; TCP/UDP then carries the connection |
| TCP/UDP | Ports, firewalls, applications | Ports identify services; firewalls filter by port/protocol |
| Firewall | TCP/UDP, IP, ports | Rules match on L3/L4 (and L7 in NGFW) |
| Cryptography | TLS/HTTPS, TCP | TLS runs above TCP to protect application data |

## 12.2 Opening a website — end to end

Imagine you type `https://example.com` into a laptop browser.

```mermaid
flowchart TD
    A[User enters domain name]
    B[Device checks DNS cache]
    C[DNS resolver returns IP address]
    D[Device determines next hop]
    E[ARP or IPv6 Neighbor Discovery finds local next-hop link address]
    F[TCP connection or QUIC connection is established]
    G[TLS protects the communication]
    H[HTTP request reaches web server]
    I[Server sends response]
    J[Browser displays webpage]
    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

A simplified explanation:
1. DHCP may already have supplied the device's IP configuration, gateway and DNS resolver.
2. DNS resolves the domain name.
3. The device determines whether the destination is local or needs a router.
4. For local IPv4 delivery, ARP may resolve the next-hop MAC address; IPv6 uses Neighbor Discovery.
5. Transport communication is established: TCP for common HTTP/1.1 or HTTP/2, or QUIC over UDP for HTTP/3.
6. TLS provides security for HTTPS.
7. Routers forward IP packets across networks.
8. Switches and access points deliver frames on local links.
9. Firewalls apply traffic rules.
10. The server processes the request and sends a response.

The exact order and protocols depend on caching, network configuration, browser behaviour and the HTTP version.

---

# 13. Critical Analysis and Technical Clarifications

The video is a useful beginner overview. Some explanations are simplified for teaching. Keep these corrections in mind.

| **Simplified statement** | **More precise explanation** |
|---|---|
| Every device has one unique IP | A device can have multiple interfaces and IP addresses; NAT can share public IPv4 addresses |
| MAC addresses cannot change | They can be changed or randomized |
| Switches send only to the intended device | Unknown unicast and broadcast frames may be flooded within a VLAN |
| A router connects a LAN to the internet | A router connects IP networks; internet access is one common use |
| Modem always converts analog to digital | Access technologies use different signalling systems; the simple analogy is not universal |
| OSI Session Layer handles all authentication | Authentication can be implemented at multiple layers |
| TCP guarantees delivery no matter what | TCP provides reliable ordered delivery while the connection remains usable; failures can still occur |
| UDP is always unreliable for applications | UDP lacks built-in reliability, but applications can add mechanisms |
| Encryption and hashing are the same | Encryption is reversible with a key; cryptographic hashes are designed to be one-way |
| Asymmetric encryption is always more secure | Security depends on algorithm, key size, implementation and key management |

## Facts, opinions and examples

- **Technical facts:** Protocol purposes, address formats, header sizes, DHCP messages and TCP/UDP behaviour.
- **Teaching models:** OSI layers and simplified packet-flow analogies.
- **Examples:** Home networks, office printers, website lookups and Caesar cipher.
- **Context added to clarify:** Modern HTTP/3 uses QUIC over UDP; IPv6 uses Neighbor Discovery rather than ARP; modern secure connections combine asymmetric and symmetric cryptography.

---

# 14. Common Mistakes and Misconceptions

| **Misconception** | **Correct understanding** |
|---|---|
| Internet and Wi-Fi are the same | Wi-Fi is a wireless LAN technology; the internet is a global network of networks |
| Router and modem are always the same | They perform different functions, though one box may combine them |
| MAC and IP are interchangeable | They work at different layers |
| DNS assigns device IP addresses | DHCP normally assigns network configuration; DNS resolves names |
| ARP finds website IP addresses | DNS resolves domain names; ARP resolves local IPv4-to-MAC mappings |
| TCP is always faster than UDP | Performance depends on protocol overhead, network conditions and application |
| A switch is the same as a router | They generally perform different forwarding functions |
| A firewall makes a network completely secure | Firewalls are only one security control |
| Encryption and hashing are identical | Encryption is reversible with a key; hashing is designed to be one-way |
| A public key must be secret | Public keys can be shared; private keys must be protected |
| A stateless firewall is always worse than a stateful one | Stateless firewalls are simpler and faster; they are appropriate for simple, high-throughput filtering |
| NGFW replaces the need for other security tools | NGFWs integrate many functions but still require endpoint protection, patching and monitoring |

---

# 15. Quick Revision Sheet

## Important definitions

| **Term** | **Definition** |
|---|---|
| Network | Connected devices communicating |
| Packet | Network-layer data unit |
| Host | Network-capable device |
| Server | System or program providing a service |
| Client | System or program requesting a service |
| ISP | Internet Service Provider |
| IP address | Logical network address |
| MAC address | Link-layer address |
| NIC | Network Interface Card |
| LAN | Local Area Network |
| WAN | Wide Area Network |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| ARP | Address Resolution Protocol |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| Firewall | System enforcing network traffic rules |
| Stateless firewall | Filters each packet independently with static rules |
| Stateful firewall | Tracks connection state and allows return traffic |
| NGFW | Next-generation firewall with DPI, IPS and app awareness |
| IDS | Detects and alerts on intrusions (passive) |
| IPS | Detects and blocks intrusions (inline) |
| Encryption | Transforming plaintext into ciphertext |
| Decryption | Recovering plaintext |
| Router | Device connecting IP networks |
| Switch | Device forwarding LAN frames |
| Repeater | Device regenerating or retransmitting signals |
| Access point | Device providing wireless LAN access |

## Important numbers

| **Item** | **Value** |
|---|---|
| OSI layers | 7 |
| Common five-layer TCP/IP teaching model | 5 |
| IPv4 address length | 32 bits |
| IPv6 address length | 128 bits |
| Common Ethernet MAC address | 48 bits |
| UDP header | 8 bytes |
| Minimum TCP header | 20 bytes |
| Maximum TCP header | 60 bytes |
| TCP header Data Offset unit | 4 bytes |
| Ethernet MTU | 1500 bytes |
| Well-known ports | 0–1023 |
| Ephemeral ports | 49152–65535 |

## Important protocols

| **Protocol** | **Main purpose** |
|---|---|
| HTTP | Web communication |
| HTTPS | Secure web communication |
| DNS | Domain-name information |
| DHCP | Automatic network configuration |
| ARP | IPv4-to-MAC resolution |
| TCP | Reliable ordered transport |
| UDP | Connectionless datagram transport |
| SMTP | Sending email |
| FTP | File transfer |
| IP | Logical addressing and packet forwarding |

## Important commands

```powershell
# Detailed network configuration
ipconfig /all

# PowerShell network configuration
Get-NetIPConfiguration

# Basic connectivity test
Test-NetConnection google.com

# Test TCP port 443
Test-NetConnection google.com -Port 443

# DNS lookup
Resolve-DnsName google.com

# IPv4 DNS record
Resolve-DnsName google.com -Type A

# IPv6 DNS record
Resolve-DnsName google.com -Type AAAA

# Alternative DNS lookup
nslookup google.com

# ARP cache
arp -a
```

---

# 16. Ten Most Important Takeaways

1. Networking enables connected devices to communicate and share resources.
2. Packets divide information into manageable units for transmission.
3. IP and MAC addresses have different purposes: logical routing and local-link delivery.
4. Switches, routers, modems, repeaters and access points perform different jobs.
5. Network topology describes how devices and links are arranged.
6. The OSI model divides communication into seven conceptual layers.
7. DHCP, ARP and DNS solve different problems: configuration, local address resolution and name resolution.
8. TCP provides reliable ordered transport; UDP provides lightweight datagram transport.
9. Firewalls range from stateless to NGFW; they enforce traffic policy but are not complete security on their own.
10. Cryptography helps protect confidentiality, integrity and authenticity when correctly designed and implemented.

---

# 17. Practical Exercises

| # | Exercise | What it tests |
|---|---|---|
| 1 | Run `ipconfig /all` and identify: your IP, MAC, gateway, DNS server | Sections 2.3, 2.7, 7.1 |
| 2 | Run `Test-NetConnection google.com -Port 443` — what does `TcpTestSucceeded: True` prove? | Sections 8, 10.3 |
| 3 | Run `Resolve-DnsName google.com -Type A` and `-Type AAAA` — compare outputs | Section 7.4 |
| 4 | Run `arp -a` and match IPs to MACs | Section 7.3 |
| 5 | Open Wireshark, capture a DHCP renewal — identify DISCOVER/OFFER/REQUEST/ACK | Section 7.2 |
| 6 | In Wireshark, capture a TCP handshake — identify SYN, SYN-ACK, ACK and the flags | Section 8.6 |
| 7 | Capture a DNS query — is it UDP or TCP? Why? | Sections 7.4, 9.1 |
| 8 | Draw the encapsulation of an HTTP request: data → TCP segment → IP packet → Ethernet frame → bits | Section 6.4 |
| 9 | Explain why a stateless firewall would block return traffic but a stateful one would not | Section 10.2 |
| 10 | Trace `https://example.com` through every layer of the OSI model | Section 12 |

---

# 18. Subnetting and CIDR

## 18.1 Why subnetting matters

Subnetting divides a large IP network into smaller logical networks. It improves:
- **Security** — separate departments or zones.
- **Performance** — smaller broadcast domains.
- **Manageability** — organized addressing.
- **Efficiency** — uses address space more carefully.

## 18.2 Key terms

| Term | Meaning |
|---|---|
| Network address | First address in a subnet (host bits all 0) |
| Broadcast address | Last address in a subnet (host bits all 1) |
| Subnet mask | Identifies which bits are network vs host |
| CIDR notation | `/n` = number of network bits (e.g., `/24`) |
| Usable hosts | 2^(host bits) − 2 |

## 18.3 Common CIDR blocks

| CIDR | Subnet mask | Total addresses | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point) |
| /32 | 255.255.255.255 | 1 | 1 (host route) |

## 18.4 Worked example: 192.168.1.0/26

- Network bits: 26, host bits: 6
- Total addresses: 2^6 = 64
- Usable hosts: 64 − 2 = 62
- Network address: 192.168.1.0
- First usable: 192.168.1.1
- Last usable: 192.168.1.62
- Broadcast: 192.168.1.63
- Next subnet starts at: 192.168.1.64

## 18.5 Private IP ranges (RFC 1918)

| Range | CIDR | Class |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | A |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | B |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | C |

Private addresses are not routable on the public internet; NAT translates them.

## 18.6 Practice problems

1. How many usable hosts in a /27? → **30**
2. What is the broadcast address of 10.0.0.0/22? → **10.0.3.255**
3. Is 192.168.1.100/26 in the same subnet as 192.168.1.130/26? → **No** (0–63 vs 64–127)

---

# 19. VLANs and Trunking

## 19.1 What is a VLAN?

A **VLAN (Virtual Local Area Network)** logically segments a physical switch into multiple separate broadcast domains.

Benefits:
- **Security** — isolate departments (e.g., HR, Finance, Guest).
- **Performance** — smaller broadcast domains.
- **Flexibility** — group users by function, not location.
- **Cost** — no extra hardware needed for segmentation.

## 19.2 Access ports vs trunk ports

| Port type | Purpose | Carries |
|---|---|---|
| Access port | Connects an end device (PC, printer) | One VLAN, untagged frames |
| Trunk port | Connects switches or switch-to-router | Multiple VLANs, tagged frames (802.1Q) |

## 19.3 802.1Q tagging

A 4-byte tag is inserted into the Ethernet frame:
- **VLAN ID:** 12 bits (1–4094 usable)
- **Priority:** 3 bits (QoS)
- **TPID:** 0x8100 (identifies the tag)

## 19.4 Inter-VLAN routing

Devices in different VLANs cannot communicate directly at Layer 2. Options:
1. **Router-on-a-stick** — one router interface with sub-interfaces per VLAN.
2. **Layer 3 switch** — switch performs routing between VLANs (SVI).
3. **Firewall** — routes and filters between VLANs (common in enterprise).

```mermaid
flowchart LR
    R[Router / L3 switch] ---|Trunk 802.1Q| SW[Switch]
    SW ---|Access VLAN 10| PC1[HR PC]
    SW ---|Access VLAN 20| PC2[Finance PC]
    SW ---|Access VLAN 30| PC3[Guest PC]
```

## 19.5 Common VLAN mistakes

- Forgetting to allow a VLAN on the trunk (`switchport trunk allowed vlan`).
- Native VLAN mismatch between switches.
- Placing a server on the wrong VLAN, breaking firewall rules.
- Not pruning unused VLANs from trunks.

---

# 20. Routing Protocols

## 20.1 Static vs dynamic routing

| Type | How it works | Pros | Cons |
|---|---|---|---|
| Static | Manually configured routes | Simple, predictable, no overhead | Doesn't adapt to failures; doesn't scale |
| Dynamic | Routers exchange routes automatically | Adapts to changes, scales | More complex, uses CPU/bandwidth |

## 20.2 Interior vs exterior protocols

- **IGP (Interior Gateway Protocol):** Within one autonomous system (AS). Examples: OSPF, EIGRP, RIP.
- **EGP (Exterior Gateway Protocol):** Between autonomous systems. Example: BGP.

## 20.3 OSPF (Open Shortest Path First)

- **Type:** Link-state IGP.
- **Metric:** Cost (based on bandwidth).
- **Algorithm:** Dijkstra's shortest path first (SPF).
- **Key concepts:**
  - **Area 0** (backbone) — all other areas connect to it.
  - **LSA** (Link-State Advertisement) — topology information.
  - **Hello packets** — discover and maintain neighbours.
- **Strengths:** Fast convergence, scalable, vendor-neutral.
- **Weaknesses:** Complex to configure and troubleshoot.

## 20.4 BGP (Border Gateway Protocol)

- **Type:** Path-vector EGP — the routing protocol of the internet.
- **Metric:** Path attributes (AS_PATH, LOCAL_PREF, MED, etc.).
- **Key concepts:**
  - **AS number** — identifies a network.
  - **Peering** — eBGP (between ASes) vs iBGP (within an AS).
  - **Route selection** — best path chosen via attribute comparison.
- **Strengths:** Scales to the entire internet, policy-based routing.
- **Weaknesses:** Slow convergence, complex, misconfigurations have global impact.

## 20.5 Route selection order (simplified)

1. Longest prefix match (most specific route wins).
2. Administrative distance (trustworthiness of source).
3. Metric (cost of the path).
4. For BGP: attribute comparison (weight → LOCAL_PREF → AS_PATH length → ...).

## 20.6 Useful routing commands (Cisco-style)

```text
show ip route
show ip ospf neighbor
show ip bgp summary
traceroute 8.8.8.8
```

---

# 21. TLS/HTTPS Deep-Dive

## 21.1 What TLS provides

- **Confidentiality** — encryption (symmetric, e.g., AES-GCM).
- **Integrity** — MAC/AEAD detects tampering.
- **Authentication** — certificates prove server identity (and optionally client).

## 21.2 TLS 1.3 handshake (simplified)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (supported ciphers, key share)
    S-->>C: ServerHello (chosen cipher, key share) + Certificate + Finished
    C->>S: Finished
    Note over C,S: Encrypted application data flows
```

TLS 1.3 reduces round trips (1-RTT, or 0-RTT with resumption) compared with TLS 1.2 (2-RTT).

## 21.3 Certificates and trust

- A **certificate** binds a public key to an identity (domain name).
- Issued by a **Certificate Authority (CA)**.
- The client trusts a set of **root CAs** pre-installed in the OS/browser.
- **Chain of trust:** Root CA → Intermediate CA → Server certificate.
- **Validation checks:** signature, expiry, hostname match, revocation (CRL/OCSP).

## 21.4 Why HTTPS uses both asymmetric and symmetric crypto

1. **Asymmetric** (e.g., ECDHE, RSA) — authenticate the server and establish a shared secret.
2. **Symmetric** (e.g., AES-GCM, ChaCha20-Poly1305) — encrypt the actual data (fast, efficient).

This hybrid approach gives both security and performance.

## 21.5 Common TLS issues

| Issue | Symptom | Fix |
|---|---|---|
| Expired certificate | Browser warning | Renew certificate |
| Hostname mismatch | Certificate not valid for domain | Correct SAN/CN |
| Untrusted CA | "Not secure" warning | Install correct chain |
| Weak cipher | Fails compliance scan | Disable old ciphers (RC4, 3DES) |
| Missing intermediate | Chain incomplete on some clients | Serve full chain |

## 21.6 Useful tools

```bash
openssl s_client -connect example.com:443 -servername example.com
curl -vI https://example.com
```

---

# 22. IPv6 Essentials

## 22.1 Why IPv6?

- IPv4 has ~4.3 billion addresses — exhausted.
- IPv6 has 2^128 addresses (≈340 undecillion).
- Simpler header, built-in autoconfiguration, no NAT required (though NAT66 exists).

## 22.2 Address format

- 128 bits, written as 8 groups of 4 hex digits: `2001:0db8:0000:0000:0000:0000:0000:0001`
- Compression rules:
  - Leading zeros in a group can be omitted: `2001:db8:0:0:0:0:0:1`
  - One run of all-zero groups can be replaced by `::` (only once): `2001:db8::1`

## 22.3 Address types

| Type | Prefix | Purpose |
|---|---|---|
| Global unicast | 2000::/3 | Internet-routable (like public IPv4) |
| Link-local | fe80::/10 | Local link only; auto-configured |
| Unique local | fc00::/7 | Private (like RFC 1918) |
| Multicast | ff00::/8 | One-to-many |
| Loopback | ::1/128 | Localhost |

## 22.4 Key differences from IPv4

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Header | Variable, with checksum | Fixed 40 bytes, no checksum |
| ARP | ARP | Neighbor Discovery (NDP) |
| Broadcast | Yes | No (multicast instead) |
| DHCP | DHCPv4 | DHCPv6 or SLAAC |
| NAT | Common | Not required (but possible) |
| Fragmentation | Routers can fragment | Only source fragments |

## 22.5 Neighbor Discovery (NDP)

NDP replaces ARP and provides:
- **Router Solicitation/Advertisement** — find routers.
- **Neighbor Solicitation/Advertisement** — resolve link-layer addresses (like ARP).
- **Redirect** — better next-hop suggestions.
- **Duplicate Address Detection (DAD)** — ensure uniqueness.

NDP uses ICMPv6 (types 133–137).

## 22.6 SLAAC (Stateless Address Autoconfiguration)

1. Host generates a link-local address.
2. Performs DAD.
3. Sends Router Solicitation.
4. Router replies with Router Advertisement (prefix, flags).
5. Host forms a global address using the prefix + interface identifier (EUI-64 or privacy extension).

No DHCP server required (though DHCPv6 can supply DNS and other options).

---

# 23. Wireshark Lab Guide

## 23.1 Setup

1. Install Wireshark from wireshark.org.
2. Select the correct interface (Wi-Fi or Ethernet).
3. Start capture; apply a display filter to focus.

## 23.2 Essential display filters

| Filter | Shows |
|---|---|
| `ip.addr == 192.168.1.10` | Traffic to/from one IP |
| `tcp.port == 443` | HTTPS traffic |
| `udp.port == 53` | DNS traffic |
| `arp` | ARP requests/replies |
| `dhcp` | DHCP traffic |
| `tcp.flags.syn == 1` | SYN packets |
| `tcp.flags.reset == 1` | RST packets |
| `icmp` | Ping and ICMP errors |
| `tls.handshake` | TLS handshake messages |
| `http.request` | HTTP requests |

## 23.3 Lab 1 — Capture a TCP handshake

1. Filter: `tcp.port == 443 && tcp.flags.syn == 1`
2. Open a website.
3. Observe SYN → SYN-ACK → ACK.
4. Note the sequence numbers and flags.

## 23.4 Lab 2 — Capture DNS

1. Filter: `dns`
2. Run `nslookup example.com`.
3. Observe the query and response.
4. Check whether it used UDP (port 53) or TCP.

## 23.5 Lab 3 — Capture DHCP

1. Filter: `dhcp`
2. Disconnect/reconnect Wi-Fi (or run `ipconfig /release` then `/renew`).
3. Identify DISCOVER, OFFER, REQUEST, ACK.
4. Note the offered IP, gateway, DNS.

## 23.6 Lab 4 — Capture ARP

1. Filter: `arp`
2. Run `arp -d *` (clear cache) then ping a local device.
3. Observe the ARP request (broadcast) and reply (unicast).

## 23.7 Lab 5 — Capture TLS handshake

1. Filter: `tls.handshake`
2. Visit an HTTPS site.
3. Identify ClientHello, ServerHello, Certificate, Finished.
4. Note the TLS version and cipher suite.

## 23.8 Lab 6 — Analyze a slow connection

1. Capture while loading a page.
2. Look for retransmissions: `tcp.analysis.retransmission`.
3. Look for zero-window: `tcp.analysis.zero_window`.
4. Check RTT: `tcp.analysis.ack_rtt`.

---

# 24. Network Security Fundamentals

## 24.1 Defense in depth

No single control is enough. Layer them:

| Layer | Controls |
|---|---|
| Perimeter | Firewall, IPS, DDoS protection |
| Network | Segmentation, VLANs, ACLs |
| Endpoint | Antivirus, EDR, patching |
| Identity | MFA, least privilege, SSO |
| Data | Encryption at rest and in transit |
| Monitoring | SIEM, logs, alerts |
| People | Training, phishing awareness |

## 24.2 Common attack types

| Attack | Description | Mitigation |
|---|---|---|
| DDoS | Flood target with traffic | Rate limiting, scrubbing, CDN |
| MITM | Intercept/modify traffic | TLS, certificate pinning |
| ARP spoofing | Fake ARP replies | Dynamic ARP Inspection, static entries |
| DNS spoofing | Fake DNS responses | DNSSEC, DNS over HTTPS |
| Port scanning | Probe open ports | Firewall, IDS alerts |
| Phishing | Trick users into revealing credentials | Training, MFA, email filtering |
| SQL injection | Inject SQL via input | Input validation, WAF, parameterized queries |
| Ransomware | Encrypt files, demand payment | Backups, patching, EDR, segmentation |
| Zero-day | Unknown vulnerability | Defense in depth, threat intel, sandboxing |

## 24.3 VPN basics

- **Site-to-site VPN** — connects two networks (e.g., branch to HQ).
- **Remote-access VPN** — connects a user to a network.
- **Protocols:** IPsec (L3), TLS-based (OpenVPN, WireGuard), SSL VPN.
- **Key concepts:** tunnel, encryption, authentication, IKE (key exchange).

## 24.4 Zero trust

Principle: **never trust, always verify**.
- No implicit trust based on network location.
- Every request authenticated and authorized.
- Micro-segmentation, least privilege, continuous monitoring.

## 24.5 Security best practices

- Patch promptly.
- Use MFA everywhere.
- Principle of least privilege.
- Segment networks.
- Encrypt data in transit and at rest.
- Log and monitor.
- Back up and test restores.
- Train users.

---

# 25. Cloud Networking Basics

## 25.1 What changes in the cloud

- No physical switches/routers you can touch — logical constructs.
- Networking is software-defined (SDN).
- Security groups and NACLs replace some firewall roles.
- Elasticity — resources scale up/down.

## 25.2 Key cloud networking concepts

| Concept | AWS | Azure | GCP |
|---|---|---|---|
| Virtual network | VPC | VNet | VPC |
| Subnet | Subnet | Subnet | Subnet |
| Firewall (stateful) | Security Group | NSG | Firewall rules |
| Firewall (stateless) | NACL | — | — |
| Load balancer | ELB/ALB/NLB | Load Balancer | Cloud Load Balancing |
| DNS | Route 53 | Azure DNS | Cloud DNS |
| VPN | Site-to-Site VPN | VPN Gateway | Cloud VPN |
| Private connection | Direct Connect | ExpressRoute | Interconnect |

## 25.3 VPC design basics

- **CIDR block** — e.g., 10.0.0.0/16.
- **Public subnet** — has route to internet gateway.
- **Private subnet** — no direct internet; uses NAT gateway.
- **Route tables** — control traffic flow.
- **Security groups** — stateful, instance-level.
- **NACLs** — stateless, subnet-level.

## 25.4 Common cloud networking patterns

```mermaid
flowchart TB
    Internet((Internet)) --- IGW[Internet Gateway]
    IGW --- PubSub[Public Subnet]
    PubSub --- NAT[NAT Gateway]
    NAT --- PrivSub[Private Subnet]
    PubSub --- ALB[Load Balancer]
    ALB --- App[App Servers in Private Subnet]
    App --- DB[(Database in Private Subnet)]
```

## 25.5 Cloud security considerations

- Least-privilege security groups.
- No public S3 buckets (unless intentional).
- Encrypt data at rest (KMS) and in transit (TLS).
- Enable flow logs and audit logs.
- Use private endpoints for services where possible.
- Regularly review IAM policies.

---

# 26. Interview Questions and Answers

## 26.1 Beginner

**Q1: What is the difference between TCP and UDP?**
A: TCP is connection-oriented, reliable, ordered, with retransmission and flow control (20+ byte header). UDP is connectionless, unreliable, unordered, low-overhead (8-byte header), used for real-time or simple query traffic.

**Q2: What happens when you type a URL into a browser?**
A: DNS resolves the domain → ARP (or NDP) resolves the next hop → TCP (or QUIC) connection → TLS handshake → HTTP request → server response → browser renders. DHCP may have configured the device earlier.

**Q3: What is the difference between a switch and a router?**
A: A switch forwards frames within a LAN using MAC addresses (Layer 2). A router forwards packets between networks using IP addresses (Layer 3).

**Q4: What is the OSI model?**
A: A 7-layer reference model: Physical, Data Link, Network, Transport, Session, Presentation, Application. Used for teaching and troubleshooting.

**Q5: What is DHCP and what does DORA stand for?**
A: Dynamic Host Configuration Protocol — automatically assigns IP configuration. DORA = Discover, Offer, Request, Acknowledge.

## 26.2 Intermediate

**Q6: What is the difference between a stateful and stateless firewall?**
A: Stateful tracks connection state and allows return traffic automatically. Stateless filters each packet independently; return traffic must be explicitly allowed.

**Q7: How does ARP work?**
A: A host broadcasts "Who has IP X?" The owner replies with its MAC. The mapping is cached. Used for IPv4 local-link resolution; IPv6 uses NDP.

**Q8: What is NAT and why is it used?**
A: Network Address Translation maps private IPs to a public IP (or pool). It conserves IPv4 addresses and hides internal topology.

**Q9: What is the TCP three-way handshake?**
A: SYN → SYN-ACK → ACK. It synchronizes sequence numbers and establishes connection state.

**Q10: What is a VLAN and why use one?**
A: A logical segmentation of a switch into separate broadcast domains. Improves security, performance, and flexibility.

## 26.3 Advanced

**Q11: How does OSPF converge?**
A: Routers exchange LSAs, build a link-state database, run SPF (Dijkstra), and install best routes. Hello packets maintain neighbours; failures trigger new LSAs and reconvergence.

**Q12: What is the difference between IDS and IPS?**
A: IDS is passive — detects and alerts. IPS is inline — detects and blocks. NGFWs integrate IPS.

**Q13: How does TLS 1.3 improve on TLS 1.2?**
A: Fewer round trips (1-RTT vs 2-RTT), removed weak ciphers, encrypted more of the handshake, 0-RTT resumption (with caveats).

**Q14: What is BGP and why does it matter?**
A: Border Gateway Protocol — the routing protocol of the internet. It exchanges routes between autonomous systems using path attributes. Misconfigurations can cause global outages.

**Q15: How would you troubleshoot "the internet is slow"?**
A: Check local link (`ipconfig`, `ping` gateway), DNS (`nslookup`), path (`traceroute`), packet loss/latency (Wireshark, `mtr`), then ISP/upstream. Compare wired vs wireless, test different destinations.

## 26.4 Scenario-based

**Q16: A user can ping 8.8.8.8 but cannot load websites. What's wrong?**
A: Likely DNS. Ping by IP works; name resolution fails. Check DNS settings (`ipconfig /all`, `nslookup`), firewall blocking UDP/53, or DNS server outage.

**Q17: Two PCs on the same switch cannot communicate. Why?**
A: Possible causes: different VLANs, wrong subnet mask, firewall on host, duplicate IP, bad cable/port, or switch MAC table issue.

**Q18: HTTPS shows a certificate warning. What do you check?**
A: Certificate expiry, hostname match (SAN), chain completeness, trusted CA, clock skew, and whether a proxy is intercepting.

**Q19: How do you secure a new web server?**
A: Patch OS/app, minimal services, host firewall, TLS with strong ciphers, WAF if public, least-privilege accounts, logging, backups, monitoring.

**Q20: What would you monitor to detect a DDoS?**
A: Traffic volume anomalies, connection counts, SYN flood indicators, upstream link utilization, application latency/errors, and ISP/scrubbing-center alerts.

---

# 27. Flashcards (Q&A Format)

| # | Front | Back |
|---|---|---|
| 1 | OSI layers (top to bottom) | Application, Presentation, Session, Transport, Network, Data Link, Physical |
| 2 | TCP header minimum size | 20 bytes |
| 3 | TCP header maximum size | 60 bytes |
| 4 | UDP header size | 8 bytes |
| 5 | IPv4 address size | 32 bits |
| 6 | IPv6 address size | 128 bits |
| 7 | MAC address size (Ethernet) | 48 bits |
| 8 | DORA stands for | Discover, Offer, Request, Acknowledge |
| 9 | TCP handshake messages | SYN, SYN-ACK, ACK |
| 10 | ARP purpose | Resolve IPv4 address to MAC on local link |
| 11 | DNS A record | Maps name to IPv4 address |
| 12 | DNS AAAA record | Maps name to IPv6 address |
| 13 | Switch operates at which layer | Layer 2 (Data Link) |
| 14 | Router operates at which layer | Layer 3 (Network) |
| 15 | Hub operates at which layer | Layer 1 (Physical) |
| 16 | Four firewall types | Stateless, Stateful, Third-generation, NGFW |
| 17 | IDS vs IPS | IDS detects/alerts (passive); IPS detects/blocks (inline) |
| 18 | Symmetric encryption example | AES |
| 19 | Asymmetric encryption example | RSA |
| 20 | Diffie–Hellman is what | Key-agreement method, not encryption |
| 21 | TLS provides | Confidentiality, integrity, authentication |
| 22 | NAT purpose | Translate private IPs to public; conserve IPv4 |
| 23 | Private IP ranges | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| 24 | /24 usable hosts | 254 |
| 25 | /30 usable hosts | 2 |
| 26 | VLAN trunk tagging standard | 802.1Q |
| 27 | OSPF algorithm | Dijkstra (SPF) |
| 28 | BGP type | Path-vector EGP |
| 29 | IPv6 replaces ARP with | Neighbor Discovery Protocol (NDP) |
| 30 | SLAAC stands for | Stateless Address Autoconfiguration |
| 31 | Command to show IP config (Windows) | `ipconfig /all` |
| 32 | Command to test TCP port (PowerShell) | `Test-NetConnection host -Port n` |
| 33 | Command to query DNS (PowerShell) | `Resolve-DnsName name` |
| 34 | Command to view ARP cache | `arp -a` |
| 35 | Wireshark filter for DNS | `dns` |
| 36 | Wireshark filter for TCP SYN | `tcp.flags.syn == 1` |
| 37 | Zero trust principle | Never trust, always verify |
| 38 | Cloud stateful firewall (AWS) | Security Group |
| 39 | Cloud stateless firewall (AWS) | NACL |
| 40 | VPN types | Site-to-site, remote-access |

---

# 28. Port Numbers Reference

## 28.1 Well-known ports (0–1023)

| Port | Protocol | Service |
|---|---|---|
| 20/21 | TCP | FTP (data/control) |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP (server/client) |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 514 | UDP | Syslog |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |

## 28.2 Registered ports (1024–49151) — selected

| Port | Protocol | Service |
|---|---|---|
| 1433 | TCP | Microsoft SQL Server |
| 1521 | TCP | Oracle DB |
| 1723 | TCP | PPTP |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 5060/5061 | TCP/UDP | SIP |
| 5432 | TCP | PostgreSQL |
| 5900 | TCP | VNC |
| 6379 | TCP | Redis |
| 8080 | TCP | HTTP alternate |
| 8443 | TCP | HTTPS alternate |
| 9200 | TCP | Elasticsearch |

## 28.3 Ephemeral ports (49152–65535)

- Used by clients as source ports.
- OS chooses from this range.
- Linux default: 32768–60999 (configurable).

---

# 29. Cable Types and Connectors

## 29.1 Copper Ethernet cables

| Category | Max speed | Max distance | Shielding |
|---|---|---|---|
| Cat3 | 10 Mbps | 100 m | UTP |
| Cat5 | 100 Mbps | 100 m | UTP |
| Cat5e | 1 Gbps | 100 m | UTP |
| Cat6 | 10 Gbps | 55 m | UTP/STP |
| Cat6a | 10 Gbps | 100 m | STP |
| Cat7 | 10 Gbps | 100 m | S/FTP |
| Cat8 | 40 Gbps | 30 m | S/FTP |

## 29.2 Connectors

| Connector | Used for |
|---|---|
| RJ-45 | Ethernet (Cat5e/6/6a) |
| RJ-11 | Telephone/DSL |
| LC | Fiber (small form factor) |
| SC | Fiber (square connector) |
| ST | Fiber (bayonet) |
| BNC | Coaxial |
| F-type | Cable TV/coax |
| SFP/SFP+ | Fiber/copper transceiver |

## 29.3 Fiber optic

| Type | Core | Distance | Source |
|---|---|---|---|
| Multimode (OM1–OM5) | 50/62.5 µm | 300–500 m | LED/VCSEL |
| Single-mode (OS1/OS2) | 9 µm | km–100 km | Laser |

**Advantages:** Immune to EMI, long distance, high bandwidth.
**Disadvantages:** Fragile, expensive, specialized tools.

## 29.4 Straight-through vs crossover

| Cable | Use |
|---|---|
| Straight-through | Different device types (PC ↔ switch) |
| Crossover | Same device types (switch ↔ switch, PC ↔ PC) |
| Auto-MDIX | Modern switches auto-detect; cable type doesn't matter |

---

# 30. Network Troubleshooting Methodology

## 30.1 Structured approach

1. **Identify the problem** — gather symptoms, ask users.
2. **Establish a theory** — likely causes based on symptoms.
3. **Test the theory** — determine next steps.
4. **Establish a plan of action** — and implement.
5. **Verify full functionality** — and implement preventive measures.
6. **Document** — findings, actions, outcomes.

## 30.2 OSI-model troubleshooting

| Layer | Check |
|---|---|
| L1 Physical | Cable connected? Link light? Power? |
| L2 Data Link | Switch port up? VLAN correct? MAC learning? |
| L3 Network | IP configured? Gateway reachable? Route exists? |
| L4 Transport | Port open? Firewall blocking? |
| L5–7 Application | Service running? DNS resolving? Cert valid? |

## 30.3 Common symptoms and causes

| Symptom | Likely cause |
|---|---|
| No link light | Bad cable, dead port, power |
| Can ping IP but not name | DNS issue |
| Can ping gateway but not internet | Routing/NAT/firewall |
| Intermittent connectivity | Duplex mismatch, cable, Wi-Fi interference |
| Slow speeds | Congestion, duplex mismatch, MTU, Wi-Fi |
| One-way audio (VoIP) | NAT/firewall, asymmetric routing |
| Certificate errors | Expired/mismatched cert, clock skew |
| 169.254.x.x address | DHCP failure (APIPA) |

## 30.4 Useful tools

| Tool | Purpose |
|---|---|
| `ping` | Reachability |
| `traceroute` / `tracert` | Path discovery |
| `mtr` | Combined ping + traceroute |
| `nslookup` / `dig` | DNS queries |
| `ipconfig` / `ip` | Interface config |
| `netstat` / `ss` | Connections and listening ports |
| `telnet` / `nc` | Port connectivity |
| Wireshark | Packet analysis |
| `curl` | HTTP testing |
| `openssl s_client` | TLS testing |

---

# 31. Network Performance Metrics

## 31.1 Key metrics

| Metric | Meaning | Typical target |
|---|---|---|
| Bandwidth | Maximum capacity | Depends on link |
| Throughput | Actual data rate | Close to bandwidth |
| Latency | Round-trip time | < 50 ms LAN, < 150 ms WAN |
| Jitter | Variation in latency | < 30 ms for VoIP |
| Packet loss | % packets dropped | < 1% for most apps |
| RTT | Round-trip time | Varies |
| Goodput | Useful data rate (excludes overhead) | — |

## 31.2 Bandwidth-delay product (BDP)

BDP = Bandwidth × RTT
- Determines how much data can be "in flight."
- TCP window must be ≥ BDP for full throughput.
- Example: 1 Gbps × 50 ms = 50 Mbps × 0.05 s = 6.25 MB in flight.

## 31.3 QoS (Quality of Service)

Prioritizes traffic:
- **Classification** — identify traffic (DSCP, ports).
- **Marking** — set priority.
- **Queuing** — schedule (priority, weighted fair).
- **Policing/shaping** — limit rates.

### DSCP classes (common)

| Class | DSCP | Use |
|---|---|---|
| EF | 46 | Voice |
| AF41 | 34 | Video |
| AF31 | 26 | Streaming |
| AF21 | 18 | Transactional |
| BE | 0 | Best effort |

## 31.4 Measuring performance

```bash
# Throughput
iperf3 -s          # server
iperf3 -c host     # client

# Latency/jitter/loss
mtr host

# Ping flood (careful)
ping -c 100 host
```

---

# 32. Wireless Networking Deep-Dive

## 32.1 Wi-Fi standards

| Standard | Marketing name | Band | Max speed |
|---|---|---|---|
| 802.11b | — | 2.4 GHz | 11 Mbps |
| 802.11g | — | 2.4 GHz | 54 Mbps |
| 802.11n | Wi-Fi 4 | 2.4/5 GHz | 600 Mbps |
| 802.11ac | Wi-Fi 5 | 5 GHz | 6.9 Gbps |
| 802.11ax | Wi-Fi 6/6E | 2.4/5/6 GHz | 9.6 Gbps |
| 802.11be | Wi-Fi 7 | 2.4/5/6 GHz | 46 Gbps |

## 32.2 Frequency bands

| Band | Channels | Pros | Cons |
|---|---|---|---|
| 2.4 GHz | 1–13 (varies) | Better range, penetrates walls | Congested, slower |
| 5 GHz | Many | Faster, less congested | Shorter range |
| 6 GHz | Many (Wi-Fi 6E) | Fastest, cleanest | Shortest range |

## 32.3 Channel width

| Width | Throughput | Interference risk |
|---|---|---|
| 20 MHz | Baseline | Low |
| 40 MHz | 2× | Medium |
| 80 MHz | 4× | High |
| 160 MHz | 8× | Very high |

## 32.4 Security

| Protocol | Status |
|---|---|
| WEP | Broken — do not use |
| WPA | Deprecated |
| WPA2 (PSK/Enterprise) | Still common; use AES |
| WPA3 | Recommended; SAE, forward secrecy |
| WPA3-Enterprise | 192-bit mode for sensitive networks |

## 32.5 Wi-Fi troubleshooting

| Symptom | Possible cause |
|---|---|
| Slow speeds | Interference, channel width, distance |
| Drops | Roaming issues, weak signal |
| Can't connect | Wrong password, auth mismatch, MAC filter |
| High latency | Congestion, airtime fairness |
| One device slow | Legacy device, low rate, bad driver |

## 32.6 Site survey

- **Passive survey:** Listen to APs, measure coverage.
- **Active survey:** Associate and measure throughput.
- **Tools:** Ekahau, NetSpot, inSSIDer, Wi-Fi Analyzer.

---

# 33. Network Documentation and Diagrams

## 33.1 Why document

- Troubleshooting faster.
- Onboarding new staff.
- Change management.
- Compliance/audit.
- Capacity planning.

## 33.2 What to document

| Item | Details |
|---|---|
| Physical topology | Cables, ports, racks, rooms |
| Logical topology | VLANs, subnets, routing |
| IP addressing | Subnets, DHCP ranges, static IPs |
| Devices | Model, firmware, serial, location |
| Credentials | Vault (not in plaintext) |
| Contacts | Vendors, ISPs, support |
| Change log | What, when, why, who |
| Backups | Config backups, schedules |

## 33.3 Diagram types

| Diagram | Purpose |
|---|---|
| Physical | Cables, racks, patch panels |
| Logical | VLANs, subnets, routing domains |
| Rack elevation | Equipment placement |
| Floor plan | AP locations, cable runs |
| Flow diagram | Traffic paths |
| Security zones | Trust boundaries, firewalls |

## 33.4 Tools

- **draw.io / diagrams.net** — free, web-based.
- **Lucidchart** — collaborative.
- **Visio** — Microsoft.
- **NetBox** — IPAM + DCIM (open source).
- **PRTG / Zabbix / LibreNMS** — monitoring.

---

# 34. Command-Line Cheat Sheet

## 34.1 Windows

```cmd
ipconfig /all              :: full IP config
ipconfig /release          :: release DHCP
ipconfig /renew            :: renew DHCP
ipconfig /flushdns         :: clear DNS cache
ipconfig /displaydns       :: show DNS cache

ping host                  :: reachability
tracert host               :: path
pathping host              :: combined
nslookup host              :: DNS
netstat -an                :: connections
netstat -rn                :: routing table
route print                :: routing table
arp -a                     :: ARP cache
arp -d *                   :: clear ARP cache
nbtstat -A ip              :: NetBIOS names

:: PowerShell
Get-NetIPConfiguration
Get-NetAdapter
Get-NetRoute
Get-DnsClientServerAddress
Test-NetConnection host -Port n
Resolve-DnsName host
Get-NetTCPConnection
```

## 34.2 Linux

```bash
ip addr                    # IP addresses
ip link                    # interfaces
ip route                   # routing table
ip neigh                   # ARP/NDP cache
ss -tuln                   # listening ports
ss -tan                    # all connections
netstat -rn                # routing (legacy)
dig host                   # DNS
dig +trace host            # full DNS trace
host host                  # simple DNS
ping -c 4 host
traceroute host
mtr host
tcpdump -i eth0            # capture
nc -zv host port           # port test
curl -v https://host       # HTTP test
openssl s_client -connect host:443
```

## 34.3 macOS

```bash
ifconfig                   # interface config
networksetup -listallnetworkservices
scutil --dns               # DNS config
route -n get default       # default route
arp -an                    # ARP cache
nslookup host
dig host
ping -c 4 host
traceroute host
lsof -i -P -n              # connections
```

---

# 35. Study Plan and Revision Schedule

## 35.1 4-week plan

| Week | Focus | Daily time | Milestone |
|---|---|---|---|
| 1 | Sections 2–6 (foundations, devices, topologies, OSI, TCP/IP) | 1 h | Draw OSI + TCP/IP from memory |
| 2 | Sections 7–9 (DHCP, ARP, DNS, TCP, UDP) | 1 h | Explain DORA, handshake, TCP vs UDP |
| 3 | Sections 10–12 + 18–20 (firewalls, crypto, subnetting, VLANs, routing) | 1.5 h | Subnet a /24 into /26s; explain firewall types |
| 4 | Sections 21–25 + review (TLS, IPv6, Wireshark, security, cloud) | 1.5 h | Complete 3 Wireshark labs; pass flashcard quiz |

## 35.2 Spaced repetition

- **Day 1:** Learn.
- **Day 2:** Review flashcards.
- **Day 4:** Review + practice problem.
- **Day 7:** Review + teach someone.
- **Day 14:** Review + hands-on lab.
- **Day 30:** Review + mock interview.

## 35.3 Active recall techniques

- **Flashcards** — front/back (Section 27).
- **Feynman technique** — explain in simple terms.
- **Draw from memory** — OSI, handshake, DORA, subnetting.
- **Teach back** — explain to a peer or rubber duck.
- **Practice problems** — subnetting, troubleshooting scenarios.
- **Labs** — Wireshark, command-line, home lab.

## 35.4 Mock interview schedule

- Week 2: Beginner questions (Q1–Q5).
- Week 3: Intermediate (Q6–Q10).
- Week 4: Advanced + scenario (Q11–Q20).

---

# 36. What to Learn Next

After mastering this file, continue with:

1. **Hands-on labs** — build a home lab with GNS3, EVE-NG, or Packet Tracer.
2. **Certifications** — CompTIA Network+, CCNA, or equivalent.
3. **Automation** — Python for network automation (Netmiko, NAPALM, Ansible).
4. **SDN and SD-WAN** — software-defined networking concepts.
5. **Network programmability** — APIs, YANG, NETCONF/RESTCONF.
6. **Advanced security** — penetration testing, SIEM, threat hunting.
7. **Cloud deep-dive** — AWS/Azure/GCP networking certifications.
8. **Wireless** — 802.11 standards, Wi-Fi 6/6E/7, wireless security.
9. **Performance** — QoS, traffic engineering, load balancing.
10. **Real-world projects** — monitor a home network, set up a VPN, segment a lab with VLANs.

---
```
