# Redundant Core Network Design
## Justice & Co. Law Associates

**Project:** Office Network Design and Configuration  
**Client:** Justice & Co. Law Associates  
**Technology:** Cisco Packet Tracer, Cisco IOS, Wireshark  
**Internship:** Ezitech  
**Intern:** Mohammad Yousuf  
**Project Phase:** Phase 1  
**Task:** Task 3 of 3 – Traffic Capture and Project Handover  
**Status:** Completed with documented capture scope

---

## 1. Project Overview

This project involves designing, configuring, testing, and documenting a small office network for Justice & Co. Law Associates.

The network separates Management and Staff devices into two logical networks using Virtual Local Area Networks (VLANs). Inter-VLAN communication is implemented through router-on-a-stick configuration, allowing devices in separate VLANs to communicate through a configured router.

The project was developed and tested in Cisco Packet Tracer. Network configurations, addressing information, connectivity test results, topology documentation, and supporting Wireshark capture evidence are included in this repository.

The main objectives are:

- Design a structured office network topology.
- Separate Management and Staff devices using VLANs.
- Configure inter-VLAN routing.
- Assign appropriate IPv4 addresses and default gateways.
- Verify connectivity between network devices.
- Capture and examine ARP and ICMP traffic using Wireshark.
- Organize all project artefacts into a client-ready handover package.

**Scope note:** The current implementation is a foundational two-VLAN office network. Although the project title refers to a redundant core design, this Phase 1 implementation does not include a second core switch, redundant router, or failover mechanism.

---

## 2. Network Topology

The network consists of:

- One Cisco ISR 4331 router (`R1-Office`)
- One Cisco Catalyst 2960 switch (`SW1-Office`)
- Two Management PCs
- Two Staff PCs
- Two VLANs
- One router trunk connection to the switch

### Network Topology Diagram

![Network Topology](docs/network-topology.png)

The topology separates Management and Staff devices into their respective VLANs. The router provides the default gateway for each VLAN and enables communication between the two networks.

### Conceptual Network Illustration

![Network Overview Illustration](docs/network-overview-illustration.png)

*Note: This is a conceptual illustration. The Packet Tracer topology screenshot represents the actual implemented network.*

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

## 4. IPv4 Addressing and VLAN Plan

The network uses two separate IPv4 subnets.

| VLAN | Department | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | Management | 10.0.1.0/26 | 255.255.255.192 | 10.0.1.1 |
| 20 | Staff | 10.0.0.0/24 | 255.255.255.0 | 10.0.0.1 |

### Device Addressing Table

| Device | VLAN | IPv4 Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| MGMT-PC01 | 10 | 10.0.1.10 | 255.255.255.192 | 10.0.1.1 |
| MGMT-PC02 | 10 | 10.0.1.11 | 255.255.255.192 | 10.0.1.1 |
| STAFF-PC01 | 20 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |
| STAFF-PC02 | 20 | 10.0.0.11 | 255.255.255.0 | 10.0.0.1 |

### Subnet Details

**VLAN 10 – Management**

- Network: `10.0.1.0/26`
- First usable address: `10.0.1.1`
- Last usable address: `10.0.1.62`
- Broadcast address: `10.0.1.63`
- Default gateway: `10.0.1.1`

**VLAN 20 – Staff**

- Network: `10.0.0.0/24`
- First usable address: `10.0.0.1`
- Last usable address: `10.0.0.254`
- Broadcast address: `10.0.0.255`
- Default gateway: `10.0.0.1`

The separate subnets provide logical segmentation between the two departments.

---

## 5. VLAN and Routing Configuration

### VLAN Configuration

The switch uses the following VLAN assignments:

| VLAN ID | VLAN Name | Department |
|---|---|---|
| 10 | MANAGEMENT | Management |
| 20 | STAFF | Staff |

### Router-on-a-Stick Configuration

The router uses subinterfaces on its GigabitEthernet interface to provide routing between VLANs.

Representative configuration:

```cisco
interface GigabitEthernet0/0/0
 no shutdown

interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 10.0.1.1 255.255.255.192

interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 10.0.0.1 255.255.255.0
```

### Switch Trunk Configuration

The switch port connected to the router is configured as a trunk to carry traffic for both VLANs.

Representative configuration:

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
```

The complete device configurations are available in:

- [`configs/router-config.txt`](configs/router-config.txt)
- [`configs/switch-config.txt`](configs/switch-config.txt)

*The complete configuration files should be treated as the authoritative configuration records. The snippets above summarize the main VLAN routing and trunking configuration.*

---

## 6. Network Connectivity Testing

Connectivity was tested from the Management PC using ping commands.

### Test Results

| Source Device | Destination | Destination Address | Result |
|---|---|---|---|
| MGMT-PC01 | MGMT-PC02 | 10.0.1.11 | Successful |
| MGMT-PC01 | Staff Gateway | 10.0.0.1 | Successful |
| MGMT-PC01 | STAFF-PC01 | 10.0.0.10 | Successful on subsequent test |
| MGMT-PC01 | STAFF-PC02 | 10.0.0.11 | Refer to saved test log |
| MGMT-PC01 | Management Gateway | 10.0.1.1 | Refer to saved test log |

The connectivity tests verify communication within the Management VLAN and routing towards the Staff network.

### Test Evidence

The test records are available in:

- [`outputs/ping-tests.txt`](outputs/ping-tests.txt)

Additional ping and traceroute output files should be included in the `outputs/` folder if they are part of the final Task 2 evidence.

---

## 7. Wireshark Traffic Capture and Analysis

Wireshark was used to capture and inspect network traffic generated during a ping test.

### Capture File

[`outputs/ping_capture.pcap`](outputs/ping_capture.pcap)

### Screenshot Evidence

![Wireshark Capture](outputs/wireshark-capture.png)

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

**Capture scope clarification:** This capture was performed on the Windows host while testing connectivity to the host's actual network gateway (`192.168.1.1`). It is separate from the simulated Cisco Packet Tracer network. Packet Tracer's simulated PC traffic does not automatically appear on the Windows host's physical network interface.

### ARP Analysis

Address Resolution Protocol (ARP) is used to discover the MAC address associated with an IPv4 address on the local network.

During a typical first-time communication with a local gateway:

1. The host checks whether the destination's MAC address is already available in its ARP cache.
2. If the mapping is unknown, the host broadcasts an ARP request.
3. The device that owns the requested IPv4 address can respond with an ARP reply containing its MAC address.
4. The host can then use the resolved MAC address to send Ethernet frames.

Useful Wireshark display filter:

```text
arp
```

### ICMP Analysis

Internet Control Message Protocol (ICMP) is used by the ping utility to test network reachability.

An IPv4 ping exchange normally contains:

- **ICMP Echo Request:** Type 8, sent by the source host.
- **ICMP Echo Reply:** Type 0, returned by the destination.

A successful exchange indicates that the destination responded to the ICMP request.

Useful Wireshark display filter:

```text
icmp
```

To display both ARP and ICMP packets:

```text
arp || icmp
```

### Analysis Summary

The capture is intended to demonstrate the relationship between ARP address resolution and ICMP connectivity testing.

ARP helps the host discover the local gateway's MAC address when necessary. ICMP Echo Request and Echo Reply packets are then used to test reachability.

The saved PCAP file provides packet-level evidence for reviewing the captured traffic. The capture should not be interpreted as evidence of communication between the simulated Packet Tracer PCs because it was collected on the Windows host outside Packet Tracer.

---

## 8. Repository Structure

The project files are organized as follows:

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

### Folder Description

| Folder / File | Purpose |
|---|---|
| `configs/` | Router and switch configuration files |
| `docs/` | Addressing plan, topology images, and handover checklist |
| `outputs/` | Connectivity test results and Wireshark evidence |
| `packet-tracer/` | Cisco Packet Tracer project file |
| `README.md` | Main project documentation and handover guide |

---

## 9. Deployment and Verification Instructions

The following steps can be used to review and reproduce the simulated network.

### Step 1: Open the Network Project

1. Install or open Cisco Packet Tracer.
2. Navigate to the `packet-tracer/` directory.
3. Open `Justice-Co-Office-Network-Task3.pkt`.
4. Review the router, switch, PCs, and network connections.

### Step 2: Review Device Configurations

1. Open the router CLI.
2. Inspect the router configuration.
3. Review the router subinterfaces for VLAN 10 and VLAN 20.
4. Open the switch CLI.
5. Verify VLAN membership and trunk configuration.

Useful verification commands:

```cisco
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show running-config
```

### Step 3: Verify Connectivity

From the Management PC command prompt, run:

```text
ping 10.0.1.11
ping 10.0.0.10
ping 10.0.0.11
ping 10.0.1.1
ping 10.0.0.1
```

Compare the results with the saved test records in the `outputs/` directory.

### Step 4: Inspect the Wireshark Capture

1. Open Wireshark on a Windows computer.
2. Select **File → Open**.
3. Open `outputs/ping_capture.pcap`.
4. Apply the `arp` display filter to inspect ARP packets.
5. Apply the `icmp` display filter to inspect ICMP packets.
6. Review Echo Request and Echo Reply packets where present.

The supplied capture represents the separately documented Windows host-to-gateway test.

---

## 10. Security and Network Design Considerations

The project uses VLAN segmentation to logically separate Management and Staff devices.

The design provides a foundation for further network improvements, including:

- Access Control Lists (ACLs) to restrict communication between departments.
- Port security on access switch ports.
- Secure device administration using SSH.
- Strong administrative passwords.
- Dedicated management access policies.
- DHCP services for automated address assignment.
- Redundant network devices and links for high availability.

These are possible future enhancements and should not be considered implemented unless they are present in the supplied configurations and Packet Tracer project.

---

## 11. Final Handover Checklist

The following checklist summarizes the project artefacts and review requirements.

### Network Design

- [x] Network topology documented.
- [x] IPv4 addressing plan documented.
- [x] Management and Staff VLANs defined.
- [x] Router-on-a-stick design implemented.
- [x] Packet Tracer project included.

### Configuration

- [x] Router configuration exported.
- [x] Switch configuration exported.
- [x] Configuration files organized in `configs/`.

### Testing and Evidence

- [x] Network connectivity tests performed.
- [x] Ping test records organized in `outputs/`.
- [x] Wireshark capture file included.
- [x] Wireshark screenshot included.
- [x] ARP and ICMP analysis documented with capture scope clarified.

### Documentation and Handover

- [x] README documentation prepared.
- [x] Addressing plan included.
- [x] Network diagrams included.
- [x] Handover checklist provided.
- [ ] GitHub repository reviewed and all files committed.
- [ ] GitHub repository visibility set to Public.
- [ ] GitHub Pages configured, if required for the submission.

*Checklist items should be marked complete only after the corresponding files and settings have been verified in the final repository.*

---

## 12. Conclusion

The project demonstrates the design and configuration of a segmented office network using Cisco Packet Tracer.

Management and Staff devices are assigned to separate VLANs and IPv4 subnets. Router-on-a-stick configuration provides inter-VLAN routing, while connectivity testing verifies communication across the network.

The repository consolidates the Packet Tracer implementation, device configurations, addressing documentation, test records, and Wireshark capture evidence into a structured handover package.

This Phase 1 implementation provides a foundation for future improvements involving network security, access control, redundancy, and infrastructure management.

---

## 13. Project Repository

**Repository:** Justice & Co. Law Associates – Office Network Design  
**Platform:** GitHub  
**Submission:** Public repository URL

The repository contains the project implementation and supporting documentation for technical review and handover.
