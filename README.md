# Network Routing and Switching Lab

## Project Overview

For this project, I created a small-scale enterprise network using Cisco Packet Tracer to build on my previous experience working with Cisco routers and switches. My goal was to configure a network with multiple departments, establish communication between different networks, and provide connectivity to a simulated Internet Service Provider (ISP). I wanted to strengthen my understanding of how Layer 2 and Layer 3 devices work together while improving my Cisco IOS command-line and network troubleshooting skills.

Project Status: In Progress

## Key Accomplishments

- Configured VLAN segmentation and access ports across three Cisco switches.
- Implemented IEEE 802.1Q trunking and inter-VLAN routing using a multilayer switch.
- Established Layer 3 connectivity using point-to-point /30 subnets.
- Configured and verified static and default routing across multiple Layer 3 devices.
- Diagnosed physical connectivity, trunk encapsulation, and routing issues.
- Configured standard ACLs and implemented NAT overload (PAT).
- Verified simulated ISP connectivity from all three departmental VLANs.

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
- Static and Default Routing
- Access Control Lists (ACLs)
- Network Address Translation (NAT/PAT)

## Network Infrastructure

- 2 Cisco 2911 Routers – Edge routing and simulated ISP connectivity
- 1 Cisco 3560-24PS Multilayer Switch – Inter-VLAN routing
- 2 Cisco 2960-24TT Access Switches – End-device connectivity
- 6 Workstations – Departmental connectivity and testing
- 2 Servers – Reserved for future configuration

## Network Addressing

| Network | Subnet | Default Gateway |
|---|---|---|
| VLAN 10 – IT | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 – HR | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 – Sales | 192.168.30.0/24 | 192.168.30.1 |

| Point-to-Point Connection | Subnet |
|---|---|
| Multilayer Switch to Edge Router | 10.0.0.0/30 |
| Edge Router to Simulated ISP | 203.0.113.0/30 |

## Configuration Process

### 1. Network Topology and Initial Verification

I started by building the network topology using two access switches, one multilayer switch, and two routers. I decided to use the multilayer switch to handle internal routing while keeping the access switches responsible for end-device connectivity. Before proceeding with the logical configuration, I used CDP and interface verification commands to identify neighboring devices and confirm the physical connections.

[CDP Neighbor Verification](Screenshots/cdp-neighbors-%20multilayer-switch.png)

### 2. VLAN Creation and Access Port Configuration

I created VLANs 10, 20, and 30 to represent the IT, HR, and Sales departments and assigned the appropriate access ports on both access switches. Something I wanted to understand better was why the multilayer switch did not display the access port assignments of its neighboring switches. This helped reinforce that VLAN port membership is maintained locally on each switch.

[Access Switch 1 VLAN Assignments](Screenshots/vlan-ports-access-switch-1.png) | [Access Switch 2 VLAN Assignments](Screenshots/vlan-ports-access-switch-2.png)

### 3. Configuring 802.1Q Trunking

To allow multiple VLANs to communicate across the switch uplinks, I configured 802.1Q trunking. One issue I encountered was that the multilayer switch initially rejected the `switchport mode trunk` command. I resolved this by manually specifying 802.1Q as the encapsulation method and then verified the trunking status, native VLAN, and allowed VLANs.

[Multilayer Switch Trunk Verification](Screenshots/trunk-multilayer-switch-%201.png) | [Access Switch 1 Trunk Verification](Screenshots/trunk-access-switch-%201.png)

### 4. Switch Virtual Interfaces and Inter-VLAN Routing

I configured Switch Virtual Interfaces (SVIs) on the multilayer switch to serve as the default gateways for each departmental network. After enabling IP routing, I verified that the workstations could reach their gateways before testing communication between VLANs. The successful ping tests confirmed that the multilayer switch was routing traffic between the tested networks.

[Switch Virtual Interface Configuration](Screenshots/svis-multilayer-switch-1.png) | [Inter-VLAN Routing Verification](Screenshots/inter-vlan-routing-verification.png)

### 5. Establishing Layer 3 Connectivity to the Edge Router

I converted FastEthernet0/24 on the multilayer switch into a Layer 3 routed interface using the `no switchport` command. Since the connection to Router0 only required two usable IP addresses, I configured a /30 subnet. I then verified connectivity and confirmed that the routing table contained the three VLAN networks and the newly established routed connection.

[Layer 3 Routed Interface Configuration](Screenshots/fa-zero-twenty-four-layer-three.png) | [Switch-to-Router Connectivity](Screenshots/switch-to-router-ping.png)

### 6. Router-to-Router Connectivity and Troubleshooting

I configured another /30 subnet between Router0 and Router1 to simulate an ISP connection. After enabling an administratively down interface, the connection continued to report a down/down status. Rather than changing the IP configuration, I checked the physical connection and discovered that the cable was connected to the wrong interface. After correcting it, both interfaces reported an up/up status, and I verified connectivity using ICMP.

### 7. Static and Default Routing

I configured a default route on the multilayer switch toward Router0, three static routes on Router0 toward the internal VLAN networks, and a default route toward the simulated ISP. During this process, I mistakenly used a /24 subnet mask when configuring the default route. I removed the incorrect route, configured the correct one, and verified the S* entry in the routing table. This helped reinforce the difference between destination networks, next-hop addresses, and the gateway of last resort.

[Edge Router Static Routes](Screenshots/router0-static-routes.png) | [Default Route Verification](Screenshots/router0-default-route.png)

### 8. Return-Path Troubleshooting and ISP Connectivity

Although an internal workstation could reach Router0, it initially could not reach Router1 because the ISP router had no return routes to the internal networks. I temporarily configured static routes on Router1 and successfully verified bidirectional connectivity. I then removed those routes in preparation for NAT/PAT to simulate an environment where the ISP does not need to maintain routes to the enterprise's private networks.

[ISP Static Return Routes](Screenshots/isp-router-static-return-routes.png) | [Workstation-to-ISP Connectivity](Screenshots/pc0-to-isp-connectivity.png)

### 9. NAT/PAT Configuration and Verification

I configured PAT on Router0 by designating the inside and outside interfaces and creating a standard ACL to identify traffic from all three VLAN networks. Using NAT overload, I configured the internal devices to share the router's external IP address of 203.0.113.1. After verifying connectivity from each VLAN, I reviewed the NAT translation table and statistics to confirm that address translation was occurring. Since the tests used ICMP, the router used ICMP identifiers rather than TCP or UDP port numbers to distinguish the traffic.

[Multi-VLAN PAT Translation Verification](Screenshots/pat-multiple-vlan-translations.png) | [NAT Translation Statistics](Screenshots/pat-translation-statistics.png)

## Cisco IOS Commands Used

| Category | Commands |
|---|---|
| Device Configuration | `enable`, `configure terminal`, `interface`, `exit`, `end`, `no shutdown`, `do`, `copy running-config startup-config` |
| VLAN Configuration | `vlan`, `name`, `switchport mode access`, `switchport access vlan` |
| Trunk Configuration | `switchport trunk encapsulation dot1q`, `switchport mode trunk` |
| Layer 3 Configuration | `interface vlan`, `ip address`, `ip routing`, `no switchport` |
| Static and Default Routing | `ip route`, `no ip route` |
| Access Control Lists | `access-list`, `show access-lists` |
| NAT/PAT Configuration | `ip nat inside`, `ip nat outside`, `ip nat inside source list 1 interface gigabitEthernet0/1 overload` |
| NAT/PAT Verification | `show ip nat translations`, `show ip nat statistics` |
| Network Verification | `show ip interface brief`, `show interfaces status`, `show interfaces`, `show interfaces trunk`, `show vlan brief`, `show cdp neighbors`, `show ip route`, `show ip arp`, `show mac address-table`, `ping` |
| Configuration Verification | `show running-config` |

## Project Progress

- [x] Network topology and physical connectivity
- [x] VLAN segmentation and access port configuration
- [x] 802.1Q trunking
- [x] SVI configuration and inter-VLAN routing
- [x] Layer 3 routed interfaces
- [x] Point-to-point subnetting
- [x] Router-to-router connectivity
- [x] Static and default routing
- [x] Access Control List configuration for NAT
- [x] NAT/PAT configuration and verification
- [x] Simulated ISP connectivity from all three VLANs
- [ ] Complete workstation connectivity verification
- [ ] Dynamic routing using OSPF
- [ ] Server configuration
- [ ] End-to-end connectivity testing
- [ ] Final configuration verification

## Lessons Learned

Although I had previous experience configuring Cisco routers and switches through my networking courses, rebuilding a network from scratch helped me identify areas where I needed additional practice, particularly remembering Cisco IOS commands, working within the correct configuration modes, and interpreting command outputs. Not everything worked on the first attempt, but troubleshooting the physical connections, trunk encapsulation, incorrect default route, and missing return routes helped me develop a more structured approach to identifying network issues. Configuring PAT also strengthened my understanding of how enterprise networks communicate externally while conserving public IPv4 addresses. As I continue working on this project, I plan to implement OSPF, compare static and dynamically learned routes, configure additional network services, and perform more extensive connectivity testing.
