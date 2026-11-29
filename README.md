# Network Routing and Switching Lab

## Project Overview

For this project, I created a small-scale enterprise network using Cisco Packet Tracer to build on my previous experience working with Cisco routers and switches. The goal was to configure a network with multiple departments, separate their traffic using VLANs, establish communication between different networks, and eventually provide connectivity to a simulated Internet Service Provider (ISP). I wanted to use this lab to get more comfortable working with Cisco IOS commands, better understand how Layer 2 and Layer 3 devices work together, and improve my network troubleshooting skills.

Project Status: In Progress
## Network Topology

![Network Topology](Screenshots/Network_topology.png)

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS Command-Line Interface (CLI)
- Windows 11
- Cisco Discovery Protocol (CDP)
- IEEE 802.1Q
- Internet Control Message Protocol (ICMP)
- IPv4 Addressing and Subnetting

## Network Infrastructure

- 2 Cisco 2911 Routers – Edge routing and simulated ISP connectivity
- 1 Cisco 3560-24PS Multilayer Switch – Inter-VLAN routing
- 2 Cisco 2960-24TT Access Switches – End-device connectivity
- 6 Workstations – Departmental connectivity and testing
- 2 Servers – Reserved for future configuration

## Cisco IOS Commands Used

| Category | Commands |
|---|---|
| Device Configuration | `enable`, `configure terminal`, `interface`, `exit`, `no shutdown`, `do`, `copy running-config startup-config` |
| VLAN Configuration | `vlan`, `name`, `switchport mode access`, `switchport access vlan` |
| Trunk Configuration | `switchport trunk encapsulation dot1q`, `switchport mode trunk` |
| Layer 3 Configuration | `interface vlan`, `ip address`, `ip routing`, `no switchport` |
| Network Verification | `show ip interface brief`, `show interfaces status`, `show interfaces trunk`, `show vlan`, `show vlan brief`, `show cdp neighbors`, `show ip route`, `ping`, `do ping` |

## Configuration Process

### 1. Network Topology and Initial Verification

I started by building the network topology using two access switches, one multilayer switch, and two routers. I decided to use the multilayer switch to handle communication between the internal networks while keeping the access switches responsible for end-device connectivity. Before proceeding with the logical configuration, I used Cisco Discovery Protocol (CDP) and interface verification commands to identify neighboring devices and confirm that the physical connections were established correctly.

[CDP Neighbor Verification](Screenshots/cdp-neighbors-%20multilayer-switch.png)

### 2. VLAN Creation and Access Port Configuration

After establishing the physical connections, I created VLANs 10, 20, and 30 to represent the IT, HR, and Sales departments. I configured the VLANs on all three switches and assigned the appropriate access ports to each department. Something I wanted to understand better was why the multilayer switch did not display the access port assignments of the switches connected to it. This helped me understand that VLAN port membership is maintained locally on each switch, regardless of its position within the network hierarchy.

[Access Switch 1 VLAN Assignments](Screenshots/vlan-ports-access-switch-1.png) | [Access Switch 2 VLAN Assignments](Screenshots/vlan-ports-access-switch-2.png)

### 3. Configuring 802.1Q Trunking

My next objective was to allow traffic from multiple VLANs to travel between the switches over the same physical connection. One issue I encountered was that the multilayer switch initially rejected the `switchport mode trunk` command. I resolved this by manually specifying 802.1Q as the encapsulation method before configuring the interfaces in trunk mode. I then used `show interfaces trunk` to verify the trunking status, native VLAN, and VLANs allowed across each connection.

[Multilayer Switch Trunk Verification](Screenshots/trunk-multilayer-switch-%201.png) | [Access Switch 1 Trunk Verification](Screenshots/trunk-access-switch-%201.png)

### 4. Switch Virtual Interfaces and Inter-VLAN Routing

To establish communication between departments, I configured Switch Virtual Interfaces (SVIs) on the multilayer switch and assigned each one an IP address that would serve as the default gateway for its respective VLAN. After enabling IP routing, I configured the workstations used for testing and verified that they could reach their default gateways before attempting communication between VLANs. The successful ping tests confirmed that the multilayer switch was routing traffic between the tested departmental networks.

[Switch Virtual Interface Configuration](Screenshots/svis-multilayer-switch-1.png) | [Inter-VLAN Routing Verification](Screenshots/inter-vlan-routing-verification.png)

### 5. Establishing Layer 3 Connectivity to the Edge Router

With inter-VLAN routing working internally, my next objective was to establish connectivity between the multilayer switch and Router0. I converted FastEthernet 0/24 into a Layer 3 routed interface using the `no switchport` command and configured a /30 subnet since the connection only required two usable IP addresses. After verifying connectivity, I reviewed the routing table and confirmed that the multilayer switch recognized four directly connected networks, consisting of the three VLAN networks and the connection to Router0.

[Layer 3 Routed Interface Configuration](Screenshots/fa-zero-twenty-four-layer-three.png) | [Routing Table Verification](Screenshots/ip-route.png)

### 6. Router-to-Router Connectivity and Troubleshooting

I configured a second /30 subnet between Router0 and Router1 to simulate connectivity to an ISP. During this process, I noticed that one of the router interfaces was administratively down. After enabling it, the connection continued to report a down/down status. Rather than making additional changes to the IP configuration, I checked the physical connection and realized that the cable was not connected to the intended interface. After correcting the connection, both interfaces reported an up/up status. My initial ping test from Router0 returned an 80% success rate, while the reverse test from Router1 returned 100%. The initial packet loss may have been related to ARP resolution, although further testing is needed to confirm consistent connectivity.

## Project Progress

- [x] Network topology and physical connectivity
- [x] VLAN segmentation and access port configuration
- [x] 802.1Q trunking
- [x] SVI configuration and inter-VLAN routing
- [x] Layer 3 routed interfaces
- [x] Point-to-point subnetting
- [x] Router-to-router connectivity
- [ ] Complete workstation connectivity verification
- [ ] Static and default routing
- [ ] Dynamic routing using OSPF
- [ ] NAT/PAT configuration
- [ ] Server configuration
- [ ] End-to-end connectivity testing
- [ ] Final configuration verification

## Lessons Learned

Although I had previous experience configuring Cisco routers and switches through my networking courses, rebuilding a network from scratch helped me identify areas where I needed additional practice, particularly remembering Cisco IOS commands and interpreting their outputs. Working through the trunk encapsulation issue and the physical connection problem between the routers reinforced the importance of following a structured troubleshooting process. As I continue working on this project, I plan to implement static and dynamic routing, compare how routes are learned and selected, and configure NAT/PAT to establish connectivity to the simulated ISP.
