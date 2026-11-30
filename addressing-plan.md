
# Network IP Addressing Plan

## Project: Justice & Co. Law Associates

### 1. Management VLAN 10

- VLAN ID: 10
- VLAN Name: MANAGEMENT
- Network Address: 10.0.1.0/26
- Subnet Mask: 255.255.255.192
- Default Gateway: 10.0.1.1
- Usable Host Range: 10.0.1.1 - 10.0.1.62
- Broadcast Address: 10.0.1.63

### 2. Staff VLAN 20

- VLAN ID: 20
- VLAN Name: STAFF
- Network Address: 10.0.0.0/24
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.0.0.1
- Usable Host Range: 10.0.0.1 - 10.0.0.254
- Broadcast Address: 10.0.0.255

### 3. Device IP Address Assignment

| Device | VLAN | IP Address | Subnet Mask | Gateway |
|---|---|---|---|---|
| R1-Office | 10 | 10.0.1.1 | 255.255.255.192 | N/A |
| R1-Office | 20 | 10.0.0.1 | 255.255.255.0 | N/A |
| Management PC 1 | 10 | 10.0.1.10 | 255.255.255.192 | 10.0.1.1 |
| Management PC 2 | 10 | 10.0.1.11 | 255.255.255.192 | 10.0.1.1 |
| Staff PC 1 | 20 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 |
| Staff PC 2 | 20 | 10.0.0.11 | 255.255.255.0 | 10.0.0.1 |

### 4. Network Configuration

- Routing Method: Router-on-a-Stick
- Inter-VLAN Routing: Enabled
- VLAN 10: Management Department
- VLAN 20: Staff Department
- Trunk Protocol: IEEE 802.1Q
- Network Simulation: Cisco Packet Tracer
