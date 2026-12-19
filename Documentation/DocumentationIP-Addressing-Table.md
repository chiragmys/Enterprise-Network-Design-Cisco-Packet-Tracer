# IP Addressing and Subnetting

## 1. Departmental VLAN and IP Address Allocation

The enterprise network uses the private IPv4 network `172.16.1.0` and its extended address space, divided into subnets for different departments.

| Department | VLAN ID | Network Address | Subnet Mask | Prefix |
|--------|---:|---|---|---|
| Sales and Marketing | 10 | 172.16.1.0 | 255.255.255.128 | /25 |
| HR and Logistics | 20 | 172.16.1.128 | 255.255.255.128 | /25 |
| Finance and Accounts | 30 | 172.16.2.0 | 255.255.255.128 | /25 |
| Admin and Public Relations | 40 | 172.16.2.128 | 255.255.255.128 | /25 |
| ICT | 50 | 172.16.3.0 | 255.255.255.128 | /25 |
| Server Room | 60 | 172.16.3.128 | 255.255.255.240 | /28 |

## 2. Server Room Address Allocation

The server room uses static IPv4 addressing for its infrastructure servers.

| Device | IP Address |
|---|---|
| Server Room Gateway | 172.16.3.129 |
| DNS Server | 172.16.3.131 |

## 3. Public WAN Address Allocation

The network connects to two Internet Service Providers (ISPs) using the following public WAN subnets.

| WAN Network | Network Address | Prefix |
|---|---|---|
| ISP Link 1 | 195.136.17.0 | /30 |
| ISP Link 2 | 195.136.17.4 | /30 |
| ISP Link 3 | 195.136.17.8 | /30 |
| ISP Link 4 | 195.136.17.12 | /30 |

## 4. Addressing Method

- DHCP is used to dynamically assign IPv4 addresses to departmental devices.
- Static IP addressing is used for servers in the server room.
- VLANs provide logical network segmentation between departments.
- Inter-VLAN routing is implemented using multilayer switches.

**Note:** This addressing plan documents the network design. Refer to the actual Packet Tracer configuration for individual interface addresses and DHCP assignments.
