# Office Network Design and Configuration
## Justice & Co. Law Associates

**Project:** Network Design, Configuration, Traffic Capture and Handover  
**Internship:** Ezitech  
**Technology:** Cisco Packet Tracer, Cisco IOS and Wireshark  
**Network Type:** Small Office Network  

---

## 1. Project Overview

This project involves designing, configuring, testing, and documenting a small office network for **Justice & Co. Law Associates**.

The network separates Management and Staff devices into different VLANs to improve network organization, logical segmentation, and administration. Inter-VLAN communication is configured through router-on-a-stick using IEEE 802.1Q encapsulation.

The project also includes connectivity testing, network configuration exports, traffic capture using Wireshark, and a handover package containing the technical documentation and supporting evidence.

The objective is to demonstrate practical networking skills, including VLAN configuration, trunking, IP addressing, inter-VLAN routing, connectivity verification, traffic inspection, and technical documentation.

## 2. Network Architecture

The network uses a Cisco ISR 4331 router connected to a Cisco Catalyst 2960 switch.

The switch provides connectivity for four office computers, separated into two VLANs:

- **VLAN 10 – MANAGEMENT:** Two management computers.
- **VLAN 20 – STAFF:** Two staff computers.

The router uses separate subinterfaces for each VLAN. The physical router-to-switch connection operates as an 802.1Q trunk, allowing traffic from both VLANs to reach the router for inter-VLAN routing.

### Network Overview Illustration

The following illustration provides a conceptual overview of the network architecture.

![Network Overview Illustration](docs/network-overview-illustration.png)

*Note: This is an illustrative architecture image, not the actual Packet Tracer implementation.*

### Actual Packet Tracer Topology

The following screenshot shows the network topology implemented in Cisco Packet Tracer.

![Actual Packet Tracer Network Topology](docs/network-topology.png)

## 3. Network Devices

| Device | Model / Type | Hostname | Purpose |
|---|---|---|---|
| Router | Cisco ISR 4331 | R1-Office | Inter-VLAN routing |
| Switch | Cisco Catalyst 2960 | SW1-Office | VLAN and device connectivity |
| PC 1 | End Device | MGMT-PC01 | Management workstation |
| PC 2 | End Device | MGMT-PC02 | Management workstation |
| PC 3 | End Device | STAFF-PC01 | Staff workstation |
| PC 4 | End Device | STAFF-PC02 | Staff workstation |

## 4. VLAN Configuration

Two VLANs were configured to logically separate Management and Staff devices.

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | MANAGEMENT | 10.0.1.0/26 | 255.255.255.192 | 10.0.1.1 |
| 20 | STAFF | 10.0.0.0/24 | 255.255.255.0 | 10.0.0.1 |

### VLAN 10 – MANAGEMENT

- Network: `10.0.1.0/26`
- Subnet Mask: `255.255.255.192`
- Default Gateway: `10.0.1.1`
- Broadcast Address: `10.0.1.63`

### VLAN 20 – STAFF

- Network: `10.0.0.0/24`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.0.0.1`
- Broadcast Address: `10.0.0.255`

## 5. IP Addressing Plan

Static IPv4 addresses were assigned to all four workstations.

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| MGMT-PC01 | 10 | 10.0.1.10 | 255.255.255.192 | 10.0.1.1 |
| MGMT-PC02 | 10 | 10.0.1.11 | 255.255.255.192 | 10.0.1.1 |
| STAFF-PC01 | 20 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |
| STAFF-PC02 | 20 | 10.0.0.11 | 255.255.255.0 | 10.0.0.1 |

The complete addressing plan is available in:

`docs/addressing-plan.md`

## 6. Router and Switch Configuration

### Router Configuration

The Cisco ISR 4331 router was configured using router-on-a-stick.

Two logical subinterfaces were created on the physical interface `GigabitEthernet0/0/0`:

- `GigabitEthernet0/0/0.10` for VLAN 10.
- `GigabitEthernet0/0/0.20` for VLAN 20.

IEEE 802.1Q encapsulation was configured on both subinterfaces.

| Interface | VLAN | IP Address |
|---|---|---|
| G0/0/0.10 | 10 | 10.0.1.1/26 |
| G0/0/0.20 | 20 | 10.0.0.1/24 |

### Switch Configuration

The Cisco Catalyst 2960 switch was configured with:

- VLAN 10 named MANAGEMENT.
- VLAN 20 named STAFF.
- Access ports assigned to the appropriate VLANs.
- A trunk connection between the switch and router.
- 802.1Q trunking to carry traffic from both VLANs.

### Configuration Files

The exported device configurations are included in the `configs` directory:

- `configs/router-config.txt`
- `configs/switch-config.txt`

These files provide the saved configuration records for the router and switch.

## 7. Connectivity Testing and Verification

Connectivity was tested using the Packet Tracer PC command prompt and the `ping` command.

The tests covered communication within the same VLAN, communication between different VLANs, and communication with the configured default gateways.

### Test Results

| Source Device | Destination | Purpose | Result |
|---|---|---|---|
| MGMT-PC01 | 10.0.1.11 | Same-VLAN connectivity | Successful |
| MGMT-PC01 | 10.0.0.10 | Inter-VLAN connectivity | Successful after retry |
| MGMT-PC01 | 10.0.0.1 | Staff VLAN gateway connectivity | Successful |

The initial inter-VLAN ping attempt experienced one timeout, while the subsequent attempt completed successfully with no packet loss.

This is consistent with an initial ARP resolution delay, although the timeout itself is not proof of its cause.

### Verification Summary

The following were verified during implementation:

- Router interfaces and subinterfaces were operational.
- VLAN 10 and VLAN 20 were configured.
- The router-to-switch trunk connection was established.
- Connected routes for both VLAN networks appeared in the router routing table.
- Same-VLAN connectivity was successful.
- Inter-VLAN connectivity was successfully established.

Detailed ping results are available in:

`outputs/ping-tests.txt`

## 8. Wireshark Traffic Capture and Analysis

Wireshark was used to capture and inspect network traffic generated from the Windows host environment.

A ping test was performed between the Windows laptop and its actual network gateway. The resulting traffic was captured through the appropriate Windows network interface and saved as a PCAP file.

### Capture Files

| File | Description |
|---|---|
| `outputs/ping_capture.pcap` | Raw Wireshark packet capture |
| `outputs/wireshark-capture.png` | Screenshot showing the Wireshark capture |

### Traffic Observed

The capture was intended to inspect traffic associated with the ping test, including:

- ICMP Echo Request packets.
- ICMP Echo Reply packets.
- ARP activity associated with resolving the gateway's MAC address.

### Important Capture Scope

The Wireshark PCAP file contains traffic captured from the **Windows host's actual network interface**.

Cisco Packet Tracer runs its own simulated network environment. Traffic generated by Packet Tracer PCs does not automatically appear on the Windows host's physical Wi-Fi or Ethernet interface.

Therefore, this capture demonstrates host-side network traffic inspection. It should not be interpreted as a direct capture of the simulated Management and Staff VLAN traffic inside Packet Tracer.

## 9. Project Directory Structure

The project files are organized into separate directories for configurations, documentation, output evidence, and the Packet Tracer project.

```text
Task 3/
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

## 10. Handover Documentation and Deliverables

The final handover package contains the following deliverables:

| Deliverable | File |
|---|---|
| Project overview and technical documentation | `README.md` |
| Router configuration | `configs/router-config.txt` |
| Switch configuration | `configs/switch-config.txt` |
| IP addressing documentation | `docs/addressing-plan.md` |
| Network handover checklist | `docs/handover-checklist.md` |
| Network architecture illustration | `docs/network-overview-illustration.png` |
| Actual Packet Tracer topology screenshot | `docs/network-topology.png` |
| Connectivity test results | `outputs/ping-tests.txt` |
| Wireshark packet capture | `outputs/ping_capture.pcap` |
| Wireshark screenshot | `outputs/wireshark-capture.png` |
| Cisco Packet Tracer project | `packet-tracer/Justice-Co-Office-Network-Task3.pkt` |

The handover checklist is provided to support review of the completed configuration, testing, documentation, and evidence.

## 11. Tools and Technologies Used

- **Cisco Packet Tracer:** Network topology design, device configuration, VLAN implementation, routing, and simulated connectivity testing.
- **Cisco IOS CLI:** Router and switch configuration and verification.
- **Wireshark:** Packet capture and network traffic inspection.
- **Windows 10/11:** Host operating system used for the Wireshark capture.
- **Markdown:** Technical documentation and project handover.

## 12. Conclusion

This project demonstrates the design and configuration of a small office network using VLAN segmentation and router-on-a-stick inter-VLAN routing.

The network was configured with separate Management and Staff VLANs, static IPv4 addressing, switch access ports, and an 802.1Q trunk connection. Connectivity was tested, device configurations were exported, and supporting technical documentation was prepared.

A separate Windows host-side Wireshark capture was also created to demonstrate basic packet capture and traffic inspection.

The completed package includes the Packet Tracer project, configuration files, addressing documentation, connectivity results, packet capture evidence, and handover checklist.

**Project Status:** Network configuration, connectivity testing, traffic capture, and handover documentation prepared.