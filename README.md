# SOHO Network Design using VLANs, DHCP, and Wireless

## Project Overview
This project demonstrates the design and implementation of a **Small Office Home Office (SOHO) Network** using **Cisco Packet Tracer**.

The network is built for **XYZ Company** branch office in Bonalbo with proper segmentation, automatic IP allocation, and wireless connectivity.

## Objective
The main objective of this project is to:

- Separate departments using VLANs
- Configure DHCP for automatic IP assignment
- Implement Inter-VLAN Routing
- Provide wireless connectivity for all departments
- Ensure communication between all VLANs

## Network Requirements
This project uses:

- **1 Router (Cisco)**
- **1 Switch (Cisco)**
- **1 Wireless Access Point**
- **Multiple PCs and Laptops**

## Departments
The office contains 3 departments:

| VLAN | Department |
|---|---|
| 10 | Admin / IT |
| 20 | Finance / HR |
| 30 | Customer Service / Reception |

## IP Addressing Plan

Base Network: `192.168.1.0/24`

| VLAN | Subnet | Gateway |
|---|---|---|
| VLAN 10 | 192.168.1.0/26 | 192.168.1.1 |
| VLAN 20 | 192.168.1.64/26 | 192.168.1.65 |
| VLAN 30 | 192.168.1.128/26 | 192.168.1.129 |

## Features Implemented

### VLAN Configuration
- Created VLAN 10, 20, and 30
- Assigned switch ports to respective VLANs

### Router-on-a-Stick
Configured subinterfaces:

- `G0/0.10`
- `G0/0.20`
- `G0/0.30`

Enabled inter-VLAN communication.

### DHCP Server Configuration
Router configured as DHCP server:

- Automatic IP allocation for each VLAN
- Gateway configuration
- DNS configuration

### Wireless Configuration
Configured 3 SSIDs:

- Admin_WiFi
- Finance_WiFi
- Customer_WiFi

Mapped each SSID to corresponding VLAN.

## Network Topology
Project topology includes:

- Router connected to Switch
- Switch connected to PCs
- Wireless AP connected to Switch
- Laptops connected via WiFi

## Testing & Verification

Performed the following tests:

```bash
ipconfig
ping 192.168.1.x
