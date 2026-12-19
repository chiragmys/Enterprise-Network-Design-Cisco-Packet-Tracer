# Enterprise Network Configuration Details

## Project Overview

This document describes the networking technologies and configurations implemented in the Enterprise Network Design project using Cisco Packet Tracer.

The project follows a hierarchical network architecture with redundant network devices, multiple departments, wireless connectivity and dual ISP connectivity.

## 1. Network Design and Implementation
Designed and implemented an enterprise network using Cisco Packet Tracer.

## 2. Hierarchical Network Architecture
Implemented a hierarchical network architecture with redundant routers and multilayer switches to improve network availability.

## 3. Dual ISP Connectivity
Connected the enterprise network to two Internet Service Providers (ISPs), with redundant connectivity between the core routers and ISPs.

## 4. Wireless Network Implementation
Provided wireless connectivity for departmental users using wireless access points.

## 5. VLAN Configuration
Created separate VLANs for the departments:

- VLAN 10 – Sales and Marketing
- VLAN 20 – HR and Logistics
- VLAN 30 – Finance and Accounts
- VLAN 40 – Admin and Public Relations
- VLAN 50 – ICT
- VLAN 60 – Server Room
- VLAN 99 – BlackHole

## 6. IPv4 Subnetting
Used the assigned private network address space and subnetted it to accommodate departmental and server requirements.

## 7. Public WAN Addressing
Configured the assigned public IPv4 WAN subnets for connectivity with both ISPs.

## 8. Basic Device Configuration
Configured device hostnames, console passwords, enable passwords, banner messages and disabled IP domain lookup.

## 9. Inter-VLAN Routing
Configured inter-VLAN routing on multilayer switches to enable communication between different departmental networks.

## 10. Multilayer Switching
Configured multilayer switches to perform both Layer 2 switching and Layer 3 routing functions.

## 11. DHCP Configuration
Configured dedicated DHCP services in the server room to dynamically allocate IP addresses to departmental clients.

## 12. Static Server Addressing
Configured static IPv4 addresses for the server infrastructure.

## 13. OSPF Routing
Implemented Open Shortest Path First (OSPF) routing to advertise routes between routers and multilayer switches.

## 14. SSH Configuration
Configured Secure Shell (SSH) for secure remote device administration on routers and Layer 3 switches.

## 15. Switch Port Security
Implemented port security for the Finance and Accounts department using:

- Maximum allowed MAC addresses: 1
- Sticky MAC address learning
- Violation mode: Shutdown

## 16. PAT Configuration
Configured Port Address Translation (PAT) using the appropriate outbound router interface IPv4 address and access control lists.

## 17. Network Connectivity Testing
Performed connectivity testing to verify communication between departmental devices, server infrastructure and network devices.

## Summary

The project demonstrates enterprise networking concepts including VLAN segmentation, subnetting, inter-VLAN routing, DHCP, OSPF, SSH, switch port security, PAT and redundant ISP connectivity.

The final Cisco Packet Tracer file contains the network implementation and can be opened to explore the topology and device configurations.
