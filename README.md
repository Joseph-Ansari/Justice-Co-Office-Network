# Office Network Design and Configuration
## Justice & Co. Law Associates

![Project](https://img.shields.io/badge/Project-Office%20Network%20Design-blue)
![Technology](https://img.shields.io/badge/Technology-Cisco%20Packet%20Tracer-1BA0D7)
![Status](https://img.shields.io/badge/Status-Phase%201%20Handover-success)

| Project Information | Details |
|---|---|
| **Client** | Justice & Co. Law Associates |
| **Project** | Office Network Design and Configuration |
| **Project Phase** | Phase 1 |
| **Internship** | Ezitech |
| **Intern** | Mohammad Yousuf |
| **Task** | Task 3 of 3 |
| **Category** | Networking |
| **Simulation Platform** | Cisco Packet Tracer |
| **Traffic Analysis Tool** | Wireshark |

---

## 1. Project Overview

This project involves designing, configuring, testing, and documenting a small office network for Justice & Co. Law Associates.

The network separates Management and Staff devices into two logical networks using Virtual Local Area Networks (VLANs). Inter-VLAN communication is implemented through router-on-a-stick configuration, allowing devices in separate VLANs to communicate through a configured router.

The network was developed and tested using Cisco Packet Tracer. The project includes the network topology, IPv4 addressing plan, router and switch configurations, connectivity test records, Wireshark capture evidence, and supporting handover documentation.

### Project Objectives

- Design a structured office network topology.
- Separate Management and Staff devices using VLANs.
- Configure inter-VLAN routing.
- Assign appropriate IPv4 addresses and default gateways.
- Verify connectivity between devices in different VLANs.
- Capture and examine ARP and ICMP traffic using Wireshark.
- Organize all project artefacts into a structured handover repository.

### Implementation Scope

This Phase 1 implementation consists of one router, one switch, and four end devices. It demonstrates VLAN segmentation and inter-VLAN routing.

Although the project title refers to a redundant core network design, actual device redundancy, failover, and redundant links are not implemented in this Phase 1 topology.

---

## 2. Network Topology

The office network consists of:

- One Cisco ISR 4331 router.
- One Cisco Catalyst 2960 switch.
- Two Management PCs.
- Two Staff PCs.
- Two VLANs.
- One 802.1Q trunk connection between the router and switch.

### Actual Network Topology

![Actual Packet Tracer Network Topology](docs/network-topology.png)

The topology separates Management and Staff devices into their respective VLANs. The router provides the default gateway for each VLAN and enables communication between the two networks.

### Conceptual Network Illustration

![Conceptual Network Overview](docs/network-overview-illustration.png)

*Note: The conceptual illustration is provided for visual understanding. The Packet Tracer topology image represents the actual implemented network.*

---

## 3. Network Devices

| Device | Model / Type | Hostname |
|---|---|---|
| Router | Cisco ISR 4331 | R1-Office |
| Switch | Cisco Catalyst 2960 | SW1-Office |
| Management PC 1 | End Device | MGMT-PC01 |
| Management PC 2 | End Device | MGMT-PC02 |
| Staff PC 1 | End Device | STAFF-PC01 |
| Staff PC 2 | End Device | STAFF-PC02 |

---

## 4. IPv4 Addressing Plan

The network uses two separate IPv4 subnets to logically separate the Management and Staff departments.

### VLAN and Subnet Information

| VLAN ID | Department | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | MANAGEMENT | 10.0.1.0/26 | 255.255.255.192 | 10.0.1.1 |
| 20 | STAFF | 10.0.0.0/24 | 255.255.255.0 | 10.0.0.1 |

### End-Device Addressing

| Device | VLAN | IPv4 Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| MGMT-PC01 | 10 | 10.0.1.10 | 255.255.255.192 | 10.0.1.1 |
| MGMT-PC02 | 10 | 10.0.1.11 | 255.255.255.192 | 10.0.1.1 |
| STAFF-PC01 | 20 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |
| STAFF-PC02 | 20 | 10.0.0.11 | 255.255.255.0 | 10.0.0.1 |

### Subnet Details

**VLAN 10 – MANAGEMENT**

- Network address: `10.0.1.0/26`
- First usable address: `10.0.1.1`
- Last usable address: `10.0.1.62`
- Broadcast address: `10.0.1.63`
- Default gateway: `10.0.1.1`

**VLAN 20 – STAFF**

- Network address: `10.0.0.0/24`
- First usable address: `10.0.0.1`
- Last usable address: `10.0.0.254`
- Broadcast address: `10.0.0.255`
- Default gateway: `10.0.0.1`

The separate subnets provide logical network segmentation between the two departments.

For additional details, refer to [`docs/addressing-plan.md`](docs/addressing-plan.md).

---

## 5. VLAN and Switch Configuration

Two VLANs are configured on the Cisco Catalyst 2960 switch.

| VLAN ID | VLAN Name | Department |
|---|---|---|
| 10 | MANAGEMENT | Management |
| 20 | STAFF | Staff |

### Switch Port Assignments

| Switch Port | VLAN | Connected Device |
|---|---:|---|
| FastEthernet0/1 | 10 | MGMT-PC01 |
| FastEthernet0/2 | 10 | MGMT-PC02 |
| FastEthernet0/3 | 20 | STAFF-PC01 |
| FastEthernet0/4 | 20 | STAFF-PC02 |
| GigabitEthernet0/1 | Trunk | R1-Office |

### Trunk Configuration

The router-facing switch interface uses 802.1Q trunking to carry traffic for VLANs 10 and 20.

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

The trunk is restricted to the VLANs used by this project.

---

## 6. Router Configuration and Inter-VLAN Routing

Inter-VLAN routing is implemented using the router-on-a-stick method.

The router uses two subinterfaces on its GigabitEthernet0/0/0 physical interface.

### Router Subinterface Configuration

```cisco
interface GigabitEthernet0/0/0
 no ip address
 no shutdown

interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 10.0.1.1 255.255.255.192

interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 10.0.0.1 255.255.255.0
```

Each subinterface acts as the default gateway for its respective VLAN.

### Routing Table

The router maintains directly connected routes for both office networks.

| Destination Network | Route Type | Interface |
|---|---|---|
| 10.0.1.0/26 | Connected | G0/0/0.10 |
| 10.0.0.0/24 | Connected | G0/0/0.20 |

### Default Route Consideration

A static default route is intentionally not configured in this Phase 1 implementation.

Both VLAN networks are directly connected to the office router. Therefore, inter-VLAN communication is handled through the router's configured subinterfaces and does not require a default route.

A default route would be used if the office network were connected to an external network or ISP. In a future deployment, the route would point towards the appropriate upstream gateway.

External routing and ISP connectivity are outside the scope of this Phase 1 implementation.

---

## 7. Network Connectivity Testing

Connectivity testing was performed using the ping utility from the Management PC.

The tests were used to verify communication within the Management VLAN, communication with the router gateways, and inter-VLAN connectivity.

### Confirmed Test Results

| Source | Destination | Destination IP | Result |
|---|---|---|---|
| MGMT-PC01 | MGMT-PC02 | 10.0.1.11 | Successful |
| MGMT-PC01 | Management Gateway | 10.0.1.1 | Successful |
| MGMT-PC01 | Staff Gateway | 10.0.0.1 | Successful |
| MGMT-PC01 | STAFF-PC01 | 10.0.0.10 | Successful on subsequent attempt |

The complete test records are provided in [`outputs/ping-tests.txt`](outputs/ping-tests.txt).

### Initial Inter-VLAN Ping Observation

During the initial ping test from MGMT-PC01 to STAFF-PC01 (`10.0.0.10`), one packet was lost out of four attempts.

This initial packet loss is consistent with the ARP resolution process. When the destination or next-hop MAC address is not already available in the ARP cache, the host may need to perform ARP resolution before the first ICMP exchange completes.

A subsequent ping test completed successfully with 0% packet loss.

This behaviour was documented as an initial address-resolution observation rather than treated as a persistent connectivity fault.

---

## 8. Wireshark Traffic Capture and Analysis

Wireshark was used to capture and inspect network traffic generated during a ping test.

### Capture Artefacts

- Capture file: [`outputs/ping_capture.pcap`](outputs/ping_capture.pcap)
- Screenshot: [`outputs/wireshark-capture.png`](outputs/wireshark-capture.png)

![Wireshark Capture Evidence](outputs/wireshark-capture.png)

### Capture Environment

| Item | Details |
|---|---|
| Capture tool | Wireshark |
| Host operating system | Windows 10/11 |
| Capture interface | Windows network interface |
| Traffic generator | Windows Command Prompt |
| Test destination | 192.168.1.1 |
| Test protocol | ICMP |
| Supporting protocol | ARP |

**Capture scope clarification:** The supplied capture was performed on the Windows host while testing connectivity to the host's actual network gateway (`192.168.1.1`). It is a separate host-side capture, not a capture of traffic between the simulated Packet Tracer PCs.

Cisco Packet Tracer simulates network traffic internally. Its simulated PC traffic does not automatically appear on the Windows host's physical Ethernet or Wi-Fi interface.

### ARP Analysis

Address Resolution Protocol (ARP) is used to discover the MAC address associated with an IPv4 address on the local network.

During communication with a local gateway:

1. The host checks whether the destination's MAC address is already available in its ARP cache.
2. If the mapping is unknown, the host broadcasts an ARP request.
3. The device owning the requested IPv4 address can respond with an ARP reply.
4. The host can then use the resolved MAC address to send Ethernet frames.

Useful Wireshark display filter:

```text
arp
```

### ICMP Analysis

Internet Control Message Protocol (ICMP) is used by the ping utility to test network reachability.

An IPv4 ping exchange normally contains:

- **ICMP Echo Request:** Type 8, sent by the source host.
- **ICMP Echo Reply:** Type 0, returned by the destination host.

A successful exchange indicates that the destination responded to the ICMP request.

Useful Wireshark display filter:

```text
icmp
```

To display both ARP and ICMP packets:

```text
arp || icmp
```

### Capture Analysis Summary

The Wireshark capture provides packet-level evidence for examining ARP address resolution and ICMP connectivity testing on the Windows host's network.

ARP helps identify the local gateway's MAC address when necessary. ICMP Echo Request and Echo Reply packets are used to test network reachability.

The capture is included as supporting traffic-analysis evidence. It is not presented as a packet capture of the simulated Packet Tracer office network.

---

## 9. Repository Structure

The project artefacts are organized into the following directory structure:

```text
Justice-Co-Office-Network/
│
├── README.md
│
├── configs/
│   ├── router-config.txt
│   └── switch-config.txt
│
├── docs/
│   ├── addressing-plan.md
│   ├── handover-checklist.md
│   ├── network-overview-illustration.png
│   └── network-topology.png
│
├── outputs/
│   ├── ping-tests.txt
│   ├── ping_capture.pcap
│   └── wireshark-capture.png
│
└── packet-tracer/
    └── Justice-Co-Office-Network-Task3.pkt
```

### Directory Descriptions

| Directory / File | Purpose |
|---|---|
| `configs/` | Router and switch configuration files |
| `docs/` | Addressing plan, topology images, and handover checklist |
| `outputs/` | Connectivity test records and Wireshark evidence |
| `packet-tracer/` | Cisco Packet Tracer project file |
| `README.md` | Main project documentation and handover guide |

---

## 10. Deployment and Verification Instructions

The following instructions can be used to review and reproduce the simulated network.

### Step 1: Open the Packet Tracer Project

1. Install or open Cisco Packet Tracer.
2. Navigate to the `packet-tracer/` directory.
3. Open `Justice-Co-Office-Network-Task3.pkt`.
4. Review the router, switch, PCs, and network connections.

### Step 2: Review Router Configuration

Open the router CLI and run:

```cisco
enable
show running-config
show ip interface brief
show ip route
```

Verify that:

- The router hostname is `R1-Office`.
- The physical router interface is operational.
- Subinterface G0/0/0.10 has address `10.0.1.1/26`.
- Subinterface G0/0/0.20 has address `10.0.0.1/24`.
- Both VLAN networks appear as directly connected routes.

### Step 3: Review Switch Configuration

Open the switch CLI and run:

```cisco
enable
show running-config
show vlan brief
show interfaces trunk
```

Verify that:

- VLAN 10 is named MANAGEMENT.
- VLAN 20 is named STAFF.
- Fa0/1 and Fa0/2 belong to VLAN 10.
- Fa0/3 and Fa0/4 belong to VLAN 20.
- Gi0/1 operates as an 802.1Q trunk.
- The trunk allows VLANs 10 and 20.

### Step 4: Verify Connectivity

From MGMT-PC01, open the command prompt and run:

```text
ping 10.0.1.11
ping 10.0.1.1
ping 10.0.0.1
ping 10.0.0.10
ping 10.0.0.11
```

Compare the results with the records in `outputs/ping-tests.txt`.

### Step 5: Inspect the Wireshark Capture

1. Open Wireshark.
2. Select **File → Open**.
3. Open `outputs/ping_capture.pcap`.
4. Apply the `arp` display filter to inspect ARP packets.
5. Apply the `icmp` display filter to inspect ICMP packets.
6. Review the captured Echo Request and Echo Reply packets where present.

The supplied capture represents the separately documented Windows host-to-gateway test.

---

## 11. Security and Future Improvements

The current network provides basic logical segmentation through VLANs and separate IPv4 subnets.

The following improvements could be considered in a future phase:

- Access Control Lists (ACLs) to control communication between departments.
- Switch port security on access ports.
- Secure device administration using SSH.
- Strong administrative authentication.
- Dedicated network management policies.
- DHCP services for automated IP address assignment.
- Redundant network devices and links for high availability.
- External gateway and ISP connectivity.

These are future enhancements and are not claimed as implemented in the current Phase 1 topology.

---

## 12. Final Handover Checklist

### Network Design

- [x] Network topology documented.
- [x] IPv4 addressing plan documented.
- [x] Management and Staff VLANs defined.
- [x] Router-on-a-stick design implemented.
- [x] Packet Tracer project prepared.

### Configuration

- [x] Router configuration exported.
- [x] Switch configuration exported.
- [x] VLAN assignments configured.
- [x] Trunk restricted to VLANs 10 and 20.
- [x] Configuration files organized in `configs/`.

### Testing and Evidence

- [x] Network connectivity tests performed.
- [x] Ping test records organized.
- [x] Initial inter-VLAN ping observation documented.
- [x] Wireshark capture file included.
- [x] Wireshark screenshot included.
- [x] ARP and ICMP analysis documented.
- [x] Wireshark capture scope clarified.

### Documentation and Handover

- [x] README documentation prepared.
- [x] Addressing plan included.
- [x] Network topology images included.
- [x] Handover checklist provided.
- [x] Default-route scope documented.
- [ ] Final repository changes committed and pushed.
- [ ] GitHub repository visibility verified as Public.
- [ ] GitHub Pages configured, if required by the submission.

---

## 13. Conclusion

The project demonstrates the design, configuration, and testing of a segmented office network for Justice & Co. Law Associates.

Management and Staff devices are assigned to separate VLANs and IPv4 subnets. Router-on-a-stick configuration provides inter-VLAN routing, while connectivity tests verify communication between devices across the network.

The repository consolidates the Packet Tracer implementation, router and switch configurations, addressing documentation, connectivity test records, Wireshark capture evidence, and handover documentation.

The Phase 1 implementation provides a foundation for future improvements involving network security, access control, external connectivity, and network redundancy.

---

## 14. Project Repository and Submission

**Project:** Justice & Co. Law Associates – Office Network Design  
**Platform:** GitHub  
**Repository:** Public GitHub repository

This repository contains the network implementation, supporting configurations, testing evidence, and documentation prepared for technical review and project handover.
