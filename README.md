# Cisco Three Router Static Routing Lab

A Cisco Packet Tracer project demonstrating enterprise-style static routing between multiple LAN segments using three Cisco routers. This project focuses on IPv4 addressing, subnetting, static route configuration, route troubleshooting, and end-to-end network connectivity verification.

---

# Table of Contents

* Overview
* Objectives
* Network Design
* IP Addressing Scheme
* Router Configuration
* Routing Configuration
* Testing & Verification
* Troubleshooting
* Skills Demonstrated
* Future Improvements
* Project Files

---

# Overview

This project simulates a small enterprise network consisting of three Cisco routers connected through point-to-point WAN links.

Each router provides connectivity to one or more LAN networks, while static routing is used to enable communication between remote networks.

The project was implemented using Cisco Packet Tracer and configured through the Cisco IOS Command Line Interface (CLI) via a console connection.

---

# Objectives

* Configure Cisco router interfaces
* Implement IPv4 addressing and subnetting
* Configure point-to-point WAN links
* Establish connectivity using static routing
* Verify routing tables
* Troubleshoot routing issues
* Test end-to-end communication between networks

---

# Network Design

## Topology

Router_01 -------- Router_02 -------- Router_03

WAN Link 1: 10.10.10.8/30

WAN Link 2: 20.20.10.12/30

---

# IP Addressing Scheme

## Router_01

| Interface | IP Address  | Subnet Mask     |
| --------- | ----------- | --------------- |
| G0/0      | 10.10.10.9  | 255.255.255.252 |
| G0/1      | 172.16.3.17 | 255.255.255.240 |
| G0/2      | 192.168.3.1 | 255.255.255.192 |

### Connected Networks

| Network               | Subnet         |
| --------------------- | -------------- |
| WAN Link to Router_02 | 10.10.10.8/30  |
| LAN-A                 | 172.16.3.16/28 |
| LAN-B                 | 192.168.3.0/26 |

---

## Router_02

| Interface | IP Address  | Subnet Mask     |
| --------- | ----------- | --------------- |
| G0/0      | 10.10.10.10 | 255.255.255.252 |
| G0/1      | 172.16.2.17 | 255.255.255.248 |
| G0/2      | 20.20.10.13 | 255.255.255.252 |

### Connected Networks

| Network               | Subnet         |
| --------------------- | -------------- |
| WAN Link to Router_01 | 10.10.10.8/30  |
| WAN Link to Router_03 | 20.20.10.12/30 |
| LAN-C                 | 172.16.2.16/29 |

---

## Router_03

| Interface | IP Address    | Subnet Mask     |
| --------- | ------------- | --------------- |
| G0/0      | 20.20.10.14   | 255.255.255.252 |
| G0/1      | 192.168.100.1 | 255.255.255.0   |
| G0/2      | 192.168.2.17  | 255.255.255.248 |

### Connected Networks

| Network               | Subnet           |
| --------------------- | ---------------- |
| WAN Link to Router_02 | 20.20.10.12/30   |
| LAN-D                 | 192.168.100.0/24 |
| LAN-E                 | 192.168.2.16/29  |

---

# Router Configuration

## Router_01

### Interface Configuration

```bash
interface GigabitEthernet0/0
 ip address 10.10.10.9 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 ip address 172.16.3.17 255.255.255.240
 no shutdown

interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.192
 no shutdown
```

---

## Router_02

### Interface Configuration

```bash
interface GigabitEthernet0/0
 ip address 10.10.10.10 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 ip address 172.16.2.17 255.255.255.248
 no shutdown

interface GigabitEthernet0/2
 ip address 20.20.10.13 255.255.255.252
 no shutdown
```

---

## Router_03

### Interface Configuration

```bash
interface GigabitEthernet0/0
 ip address 20.20.10.14 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/2
 ip address 192.168.2.17 255.255.255.248
 no shutdown
```

---

# Routing Configuration

## Router_01

```bash
ip route 172.16.2.16 255.255.255.248 10.10.10.10

ip route 20.20.10.12 255.255.255.252 10.10.10.10

ip route 192.168.100.0 255.255.255.0 10.10.10.10

ip route 192.168.2.16 255.255.255.248 10.10.10.10
```

---

## Router_02

```bash
ip route 172.16.3.16 255.255.255.240 10.10.10.9

ip route 192.168.3.0 255.255.255.192 10.10.10.9

ip route 192.168.100.0 255.255.255.0 20.20.10.14

ip route 192.168.2.16 255.255.255.248 20.20.10.14
```

---

## Router_03

```bash
ip route 172.16.2.16 255.255.255.248 20.20.10.13

ip route 10.10.10.8 255.255.255.252 20.20.10.13

ip route 172.16.3.16 255.255.255.240 20.20.10.13

ip route 192.168.3.0 255.255.255.192 20.20.10.13
```

---

# Testing & Verification

## Verify Interface Status

```bash
show ip interface brief
```

Expected Result:

* All interfaces are UP/UP
* Correct IP addresses assigned

---

## Verify Routing Table

```bash
show ip route
```

Expected Result:

* Connected routes marked with C
* Local routes marked with L
* Static routes marked with S

---

## Connectivity Tests

### Router-to-Router

```bash
ping 10.10.10.10
ping 20.20.10.14
```

### End-to-End Connectivity

```bash
ping 172.16.2.17
ping 172.16.3.17
ping 192.168.3.1
ping 192.168.100.1
ping 192.168.2.17
```

---

# Expected Results

| Test                          | Status |
| ----------------------------- | ------ |
| Router-to-Router Connectivity | PASS   |
| Static Route Reachability     | PASS   |
| End-to-End LAN Communication  | PASS   |
| Routing Table Verification    | PASS   |

---

# Troubleshooting

During implementation, an incorrect next-hop IP address was configured on Router_02.

Incorrect Route:

```bash
ip route 192.168.100.0 255.255.255.0 20.20.20.14
```

Correct Route:

```bash
ip route 192.168.100.0 255.255.255.0 20.20.10.14
```

Correction Procedure:

```bash
no ip route 192.168.100.0 255.255.255.0 20.20.20.14

ip route 192.168.100.0 255.255.255.0 20.20.10.14
```

This troubleshooting exercise improved understanding of static route next-hop selection and routing table behavior.

---

# Skills Demonstrated

* Cisco IOS CLI
* Static Routing
* IPv4 Addressing
* Subnetting
* WAN Configuration
* LAN Configuration
* Routing Table Analysis
* Network Troubleshooting
* Console-Based Router Management
* Cisco Packet Tracer Simulation

---

# Future Improvements

* RIP Version 2
* OSPF Routing Protocol
* EIGRP Routing Protocol
* DHCP Services
* VLAN Segmentation
* Inter-VLAN Routing
* NAT/PAT
* Access Control Lists (ACLs)
* Layer 3 Switching
* Internet Connectivity Simulation

---

# Project Files

```text
three-router-static-routing-lab/

├── README.md
├── three-router-static-routing.pkt

├── router-configs/
│   ├── Router01.txt
│   ├── Router02.txt
│   └── Router03.txt

├── screenshots/
│   ├── topology.png
│   ├── router01-show-ip-route.png
│   ├── router02-show-ip-route.png
│   ├── router03-show-ip-route.png
│   ├── router01-show-ip-interface-brief.png
│   ├── router02-show-ip-interface-brief.png
│   ├── router03-show-ip-interface-brief.png
│   └── router01-ping.png
│   └── ent-to-end-ping.png
```

---

# Author

**Hasitha Ramesh**

IT Undergraduate | Networking Student

GitHub: https://github.com/hasitha-ramesh

---

# Key Learning Outcomes

This project provided hands-on experience in configuring Cisco routers, implementing static routing, troubleshooting routing issues, and verifying network connectivity. The lab demonstrates foundational networking skills commonly required for Network Support Engineer, Network Administrator, NOC Engineer, and Data Center Technician internship roles.
