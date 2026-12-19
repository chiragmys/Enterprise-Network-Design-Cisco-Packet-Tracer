# Enterprise Network Design and Implementation Using Cisco Packet Tracer

## Project Overview

This project focuses on designing and implementing a multi-department enterprise network using **Cisco Packet Tracer**.

The network follows a hierarchical architecture and incorporates redundancy, VLAN segmentation, inter-VLAN routing, wireless connectivity, centralized DHCP services, dynamic routing and network security.

The enterprise network connects multiple departments across three floors and provides redundant connectivity to two Internet Service Providers (ISPs).

## Network Topology

The complete Cisco Packet Tracer network topology is available in the project file:

**[Enterprise Networking Project.pkt]**

A visual topology screenshot will be added here.

## Project Objectives

- Design a hierarchical enterprise network.
- Implement redundant core routers and multilayer switches.
- Establish connectivity with two ISPs.
- Create departmental VLANs and separate subnets.
- Implement inter-VLAN routing.
- Provide wireless connectivity to departmental users.
- Configure centralized DHCP services.
- Implement OSPF dynamic routing.
- Configure SSH for secure remote management.
- Implement switch port security.
- Configure PAT for network address translation.
- Verify network communication and functionality.

## Network Architecture

The network consists of:

- 2 Core Routers
- 2 Multilayer Switches
- Departmental Access Switches
- Wireless Access Points
- PCs, Laptops, Tablets and Printers
- DHCP, DNS and Email Servers
- 2 Internet Service Providers

The network is organized into three floors:

| Floor | Departments |
|---|---|
| First Floor | Sales and Marketing, HR and Logistics |
| Second Floor | Finance and Accounts, Admin and Public Relations |
| Third Floor | ICT, Server Room |

## VLAN and IP Addressing

| Department | VLAN | Network |
|---|---:|---|
| Sales and Marketing | 10 | 172.16.1.0/25 |
| HR and Logistics | 20 | 172.16.1.128/25 |
| Finance and Accounts | 30 | 172.16.2.0/25 |
| Admin and Public Relations | 40 | 172.16.2.128/25 |
| ICT | 50 | 172.16.3.0/25 |
| Server Room | 60 | 172.16.3.128/28 |

VLAN 99 is also configured as a BlackHole VLAN.

Refer to [IP Addressing and Subnetting Documentation](Documentation/IP-Addressing-Table.md) for more details.

## Technologies and Configurations Implemented

| No. | Configuration | Description |
|---:|---|---|
| 1 | Network Design | Enterprise topology using Packet Tracer |
| 2 | Hierarchical Architecture | Redundant routers and multilayer switches |
| 3 | Dual ISP Connectivity | Two ISP connections |
| 4 | Wireless Networking | Departmental wireless access |
| 5 | VLAN Configuration | Departmental network segmentation |
| 6 | IPv4 Subnetting | Subnet allocation |
| 7 | WAN Addressing | Public WAN IPv4 addressing |
| 8 | Basic Device Configuration | Hostnames, passwords and banners |
| 9 | Inter-VLAN Routing | Communication between VLANs |
| 10 | Multilayer Switching | Layer 2 and Layer 3 functionality |
| 11 | DHCP | Dynamic IPv4 allocation |
| 12 | Static IP Addressing | Server infrastructure |
| 13 | OSPF | Dynamic routing |
| 14 | SSH | Secure remote administration |
| 15 | Port Security | Sticky MAC and shutdown violation |
| 16 | PAT | Port Address Translation |
| 17 | Connectivity Testing | End-to-end communication testing |

## Network Security

The project incorporates multiple network security features, including:

- Password-based device access.
- SSH for secure remote management.
- Switch port security.
- Sticky MAC address learning.
- Shutdown violation mode.
- Access control lists for PAT implementation.

## Network Testing and Verification

Network functionality is verified using:

- Ping connectivity tests.
- DHCP address allocation.
- VLAN verification.
- Routing table inspection.
- OSPF neighbor verification.
- NAT/PAT translation verification.
- Port security verification.
- SSH access testing.

Detailed screenshots of these tests will be available in the Screenshots folder.

## Project Files

| File / Folder | Description |
|---|---|
| Enterprise Networking Project.pkt | Complete Cisco Packet Tracer implementation |
| Documentation/ | Network design and configuration documentation |
| Screenshots/ | Network topology and configuration evidence |

## How to Open the Project

1. Download or clone this repository.
2. Install Cisco Packet Tracer.
3. Open `Enterprise Networking Project.pkt`.
4. Explore the network topology.
5. Open individual devices to inspect their configurations.
6. Perform connectivity tests to verify network functionality.

## Learning Outcomes

This project provides practical experience with:

- Enterprise network design.
- Cisco IOS configuration.
- VLANs and subnetting.
- Inter-VLAN routing.
- Dynamic routing using OSPF.
- DHCP and DNS services.
- Wireless networking.
- Network security.
- NAT/PAT.
- Network troubleshooting.

## Author

**Chirag**

GitHub: [@chiragmys](https://github.com/chiragmys)

---

*This project was developed as a hands-on networking project using Cisco Packet Tracer to demonstrate practical CCNA networking concepts.*
