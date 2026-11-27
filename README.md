# Redundant Core Network Design for Justice & Co. Law Associates

## Phase 1: Office Network Design and Subnetting

**Intern:** Mohammad Yousuf\
**Department:** Technology -- Networking\
**Project:** Redundant Core Network Design -- Phase 1\
**Task:** 1 -- Design and Subnet the Office Network\
**Tool:** Cisco Packet Tracer

------------------------------------------------------------------------

## 1. Project Overview

This task covers the design of a basic office network for Justice &
Co. Law Associates. The proposed network separates users into two
logical departmental LANs:

-   **Management:** VLAN 10
-   **Staff:** VLAN 20

The topology contains one router, one switch, and two example PCs for
each department. The purpose of this task is to prepare the network
topology, IPv4 addressing plan, and VLSM calculations.

> **Scope note:** This document covers Task 1 only. Router and switch
> configuration, connectivity testing, and Wireshark traffic capture are
> not included in this task unless separately requested by the mentor.

## 2. Network Topology

The topology was created in Cisco Packet Tracer.

![Network topology](network_topology.png)

### Devices and connections

  Device             Quantity Purpose
  ---------------- ---------- ------------------------------------
  Router                    1 Intended inter-VLAN routing device
  Switch                    1 Connects the end devices
  Management PCs            2 Example Management endpoints
  Staff PCs                 2 Example Staff endpoints

  Source       Destination   Interface / Port
  ------------ ------------- ----------------------------------
  Router       Switch        Router G0/0/0 to Switch G0/1
  MGMT-PC01    Switch        PC FastEthernet0 to Switch Fa0/1
  MGMT-PC02    Switch        PC FastEthernet0 to Switch Fa0/2
  STAFF-PC01   Switch        PC FastEthernet0 to Switch Fa0/3
  STAFF-PC02   Switch        PC FastEthernet0 to Switch Fa0/4

*If the actual interfaces used in the Packet Tracer file differ, update
this table to match the saved topology.*

## 3. VLAN Plan

    VLAN ID VLAN Name    Department
  --------- ------------ ------------
         10 MANAGEMENT   Management
         20 STAFF        Staff

The VLANs are intended to keep the two departments logically separated.
Inter-VLAN routing can be configured in the later configuration task.

## 4. IPv4 Addressing Plan

The design uses private IPv4 addresses from the `10.0.0.0/8` address
space.

The project brief does not state the required number of hosts in either
department. Therefore, the following host capacities are **planning
assumptions for this example design**, not client-provided requirements:

-   Staff: up to 200 hosts
-   Management: up to 50 hosts

  Parameter                   Staff           Management
  --------------------------- --------------- -----------------
  VLAN ID                     20              10
  Network address             10.0.0.0        10.0.1.0
  Prefix                      /24             /26
  Subnet mask                 255.255.255.0   255.255.255.192
  Default gateway (planned)   10.0.0.1        10.0.1.1
  First usable address        10.0.0.1        10.0.1.1
  Last usable address         10.0.0.254      10.0.1.62
  Broadcast address           10.0.0.255      10.0.1.63
  Usable host capacity        254             62

The two allocated subnets do not overlap and are both within the
required private `10.0.0.0/8` range.

## 5. Example End-Device Address Assignments

These are example static addresses for the four PCs shown in the
topology.

  -----------------------------------------------------------------------------
  Device         Department     IP address     Subnet mask       Planned
                                                                 default
                                                                 gateway
  -------------- -------------- -------------- ----------------- --------------
  MGMT-PC01      Management     10.0.1.10      255.255.255.192   10.0.1.1

  MGMT-PC02      Management     10.0.1.11      255.255.255.192   10.0.1.1

  STAFF-PC01     Staff          10.0.0.10      255.255.255.0     10.0.0.1

  STAFF-PC02     Staff          10.0.0.11      255.255.255.0     10.0.0.1
  -----------------------------------------------------------------------------

## 6. Design Rationale

VLSM is used to allocate subnet sizes according to the proposed host
requirements. The Staff network is allocated a `/24` subnet, which
supports 254 usable host addresses. The Management network is allocated
a `/26` subnet, which supports 62 usable host addresses.

The larger subnet is allocated first. The selected network ranges are
separate, so the addressing plan has no overlap.

The router is included as the device intended to provide routing between
the departmental VLANs in a later task. The exact router and switch
configuration is outside the scope of this subnetting task.

## 7. Project Files

  File                              Description
  --------------------------------- -----------------------------------------------
  `Justice-Co-Office-Network.pkt`   Cisco Packet Tracer topology file
  `network_topology.png`            Exported topology image
  `subnet_calc.txt`                 VLSM calculation details
  `README.md`                       Project overview and addressing documentation

## 8. Task 1 Completion Checklist

-   [x] Two departmental LANs represented in the topology
-   [x] Router and switch included in the topology
-   [x] VLAN IDs and departmental names identified
-   [x] IPv4 subnet plan prepared
-   [x] Network, broadcast, gateway, host range, and subnet mask
    documented
-   [x] VLSM calculations documented separately
-   [x] Address ranges checked for overlap
-   [ ] Confirm proposed host-count assumptions with mentor, if required
-   [ ] Verify that the topology image and Packet Tracer file are
    included in the repository

**Scope:** This submission documents the design and subnetting work for
Task 1. Router/switch configuration, ping and traceroute verification,
and Wireshark capture are reserved for the subsequent tasks in the
project brief.
