# Redundant Core Network Design
## Justice & Co. Law Associates

**Project:** Office Network Design and Configuration  
**Technology:** Cisco Packet Tracer  
**Internship:** Ezitech  
**Intern:** Mohammad Yousuf

---

## 1. Project Overview

This project involves designing and configuring a small office network for Justice & Co. Law Associates.

The network separates Management and Staff devices into different VLANs to improve network organization and provide inter-VLAN communication through a router.

## 2. Network Topology

The network consists of:
- One Cisco router
- One Cisco 2960 switch
- Two Management PCs
- Two Staff PCs

The router connects to the switch through an 802.1Q trunk. Router subinterfaces provide gateways for both VLANs.

## 3. VLAN and IP Addressing Plan

| VLAN | Department | Network | Subnet Mask | Gateway |
|---|---|---|---|---|
| 10 | Management | 10.0.1.0/26 | 255.255.255.192 | 10.0.1.1 |
| 20 | Staff | 10.0.0.0/24 | 255.255.255.0 | 10.0.0.1 |

The host capacity assumptions are 50 Management devices and 200 Staff devices.

Detailed subnet calculations are available in `subnet_calc.txt`.

## 4. PC Addressing

| Device | IP Address | VLAN | Default Gateway |
|---|---|---|---|
| MGMT-PC01 | 10.0.1.10 | 10 | 10.0.1.1 |
| MGMT-PC02 | 10.0.1.11 | 10 | 10.0.1.1 |
| STAFF-PC01 | 10.0.0.10 | 20 | 10.0.0.1 |
| STAFF-PC02 | 10.0.0.11 | 20 | 10.0.0.1 |

## 5. Switch Configuration

- VLAN 10: Management
- VLAN 20: Staff
- Fa0/1–Fa0/2: Management access ports
- Fa0/3–Fa0/4: Staff access ports
- Gi0/1: Trunk connection to the router
- Allowed trunk VLANs: 10, 20

## 6. Router Configuration

The router uses Router-on-a-Stick configuration.

- G0/0/0.10: Management VLAN gateway
- G0/0/0.20: Staff VLAN gateway
- 802.1Q encapsulation is used to identify VLAN traffic.

See `router-startup-config.txt` for the exported saved router configuration.

## 7. Verification

Connectivity is tested using:
- Ping between PCs in different VLANs.
- Ping to both router gateways.
- Traceroute between Management and Staff networks.

Actual test results are stored in the `outputs/` directory.

## 8. Project Files

| File | Description |
|---|---|
| `subnet_calc.txt` | Subnetting calculations |
| `network_topology.png` | Network topology diagram |
| `router-startup-config.txt` | Saved router configuration |
| `Justice-Co-Office-Network-Task2.pkt` | Packet Tracer project |
| `outputs/ping.txt` | Ping test results |
| `outputs/traceroute.txt` | Traceroute results |
| `outputs/routing-table.txt` | Router routing table |

## 9. Design Assumptions

The Management and Staff host requirements were assumed to be 50 and 200 devices respectively because exact host counts were not specified in the project design brief.

---

**Project Status:** Task 2 configuration and verification completed.
