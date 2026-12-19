# Enterprise Network Design

## 1. Introduction

This project demonstrates the design and implementation of a multi-department enterprise network using Cisco Packet Tracer.

The network is designed to provide reliable communication, network segmentation, wireless connectivity, centralized IP address allocation, secure device administration and redundant Internet connectivity.

## 2. Network Architecture

The network follows a hierarchical architecture consisting of:

- Core network routers
- Multilayer switches
- Departmental access switches
- Wireless access points
- End-user devices
- Dedicated server infrastructure
- Two Internet Service Providers

## 3. Departmental Network Design

The enterprise network is divided into six logical departments:

1. Sales and Marketing
2. HR and Logistics
3. Finance and Accounts
4. Admin and Public Relations
5. ICT
6. Server Room

Each department has a dedicated VLAN and subnet.

## 4. Redundancy and Availability

Two core routers, two multilayer switches and two ISP connections are incorporated into the design to provide network redundancy.

## 5. Routing and Switching

Multilayer switches handle inter-VLAN routing, while OSPF is used for dynamic route advertisement across the network.

## 6. Wireless Connectivity

Wireless access points provide network access to laptops, tablets and other wireless clients in the respective departments.

## 7. Server Infrastructure

Dedicated servers provide DHCP, DNS and email-related network services.

Departmental clients obtain their IPv4 configuration dynamically through DHCP, while server devices use static addressing.

## 8. Network Security

The implementation includes:

- Device access passwords
- Login banner messages
- SSH remote administration
- Finance department switch port security
- Sticky MAC address learning
- Shutdown violation mode
- PAT and access control lists

## 9. Network Testing

Connectivity and network functionality are verified using ping tests, routing information, DHCP address allocation and relevant device configuration commands.

## 10. Project Outcome

The completed design demonstrates the implementation of an enterprise network with departmental segmentation, dynamic routing, wireless access, network security and redundant ISP connectivity.

Refer to the accompanying Packet Tracer file for the complete network topology and device configurations.
