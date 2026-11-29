# Enterprise Network Infrastructure Deployment

## Project Overview

An enterprise network infrastructure project
based on real-world network deployments personally
undertaken across multiple organisations in Nigeria.

This project demonstrates enterprise LAN design,
network installation, Cisco switching, Sophos
firewall integration, VLAN segmentation, routing,
WAN connectivity and network security.

The reference architecture and configurations
have been reconstructed for professional portfolio
and technical demonstration purposes.

## Professional Background

As a Lead Network Engineer at Heritage Worldwide
Synergy Ltd, my responsibilities have included:

- Network infrastructure planning and design.
- Enterprise network installation.
- Structured cabling implementation.
- Core and access switch configuration.
- Firewall installation and configuration.
- LAN and WAN connectivity.
- Network security implementation.
- Network troubleshooting and maintenance.
- Infrastructure testing and project handover.

## Project Objectives

- Design a scalable enterprise network.
- Implement hierarchical network architecture.
- Configure core and access switches.
- Implement VLAN-based network segmentation.
- Configure inter-VLAN routing.
- Integrate Sophos firewall security.
- Establish reliable internet connectivity.
- Design WAN redundancy and failover.
- Improve network performance and security.
- Simplify network administration.

## Technologies and Protocols

| Technology | Purpose |
|---|---|
| Cisco IOS | Switch configuration |
| Sophos Firewall | Network perimeter security |
| IEEE 802.1Q | VLAN trunking |
| VLAN | Logical network segmentation |
| Layer 3 Switching | Inter-VLAN routing |
| TCP/IP | Network communication |
| DHCP | Dynamic IP addressing |
| DNS | Name resolution |
| NAT/PAT | Internet connectivity |
| RSTP | Loop prevention |
| ACL | Traffic filtering |
| LACP | Link aggregation |
| SD-WAN | WAN path management |
| IPsec VPN | Secure site-to-site connectivity |
| SSH | Secure remote administration |

## Original Network Architecture

```mermaid
flowchart TD
    ISP((Internet / ISP))
    FW[Sophos Firewall / Gateway]
    CORE[Core Switch]

    ISP --> FW
    FW --> CORE

    CORE --> ASW1[Access Switch 01]
    CORE --> ASW2[Access Switch 02]
    CORE --> ASW3[Access Switch 03]
    CORE --> ASW4[Access Switch 04]
```

This topology represents the basic hierarchical
network architecture used as the foundation
for this portfolio project.

## Enhanced Enterprise Reference Architecture

```mermaid
flowchart TD
    ISP1((Primary ISP))
    ISP2((Secondary ISP))

    ISP1 --> FW
    ISP2 --> FW

    FW[Sophos Firewall - WAN Failover and NAT]

    FW -->|10.255.255.0/30| CORE

    subgraph LAN[Enterprise LAN Infrastructure]

        CORE[Layer 3 Core Switch]

        CORE -->|802.1Q Trunk| ASW1[Access Switch 01]
        CORE -->|802.1Q Trunk| ASW2[Access Switch 02]
        CORE -->|802.1Q Trunk| ASW3[Access Switch 03]
        CORE -->|802.1Q Trunk| ASW4[Access Switch 04]

        ASW1 --> STAFF[Staff Workstations]
        ASW2 --> ADMIN[Administration]
        ASW3 --> SERVER[Servers]
        ASW4 --> CCTV[CCTV and NVR]
        ASW4 --> WIFI[Wireless Access Points]

        STAFF --> V10[VLAN 10]
        ADMIN --> V20[VLAN 20]
        SERVER --> V30[VLAN 30]
        CCTV --> V40[VLAN 40]
        WIFI --> V50[VLAN 50 and 60]

    end
```

The enhanced architecture is an illustrative
reference design. Device models, VLAN assignments,
IP addresses and redundancy settings may differ
from the original production deployments.

## Network IP Addressing Plan

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Administration | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |
| 40 | CCTV | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Corporate Wi-Fi | 192.168.50.0/24 | 192.168.50.1 |
| 60 | Guest Wi-Fi | 192.168.60.0/24 | 192.168.60.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 999 | Unused Native VLAN | None | None |

## Network Device Addressing

| Device | Management or Transit IP |
|---|---|
| Sophos Firewall | 10.255.255.1/30 |
| Core Switch Transit | 10.255.255.2/30 |
| Core Switch Management | 192.168.99.1 |
| Access Switch 01 | 192.168.99.11 |
| Access Switch 02 | 192.168.99.12 |
| Access Switch 03 | 192.168.99.13 |
| Access Switch 04 | 192.168.99.14 |

All IP addresses are illustrative private addresses.

## Routing Architecture

The Layer 3 core switch provides default gateways
for internal VLANs and performs inter-VLAN routing.

The core switch uses a default route pointing
towards the Sophos firewall.

The Sophos firewall maintains return routes
towards the internal VLAN networks through
the core switch.

```text
Core Switch Default Route:

0.0.0.0/0 via 10.255.255.1

Sophos Firewall Return Routes:

192.168.10.0/24 via 10.255.255.2
192.168.20.0/24 via 10.255.255.2
192.168.30.0/24 via 10.255.255.2
192.168.40.0/24 via 10.255.255.2
192.168.50.0/24 via 10.255.255.2
192.168.60.0/24 via 10.255.255.2
192.168.99.0/24 via 10.255.255.2
```

## Network Implementation Methodology

1. Conduct network site assessment.
2. Identify business and technical requirements.
3. Develop the logical and physical network design.
4. Prepare network equipment.
5. Install structured cabling infrastructure.
6. Install and configure the Sophos firewall.
7. Install and configure the core switch.
8. Install and configure access switches.
9. Create VLANs and configure trunk links.
10. Configure routing and IP addressing.
11. Configure DHCP and network security.
12. Test internal and external connectivity.
13. Validate network performance.
14. Document configurations and hand over.

## Network Security Design

The proposed security architecture includes:

- VLAN-based network segmentation.
- Firewall-based perimeter protection.
- Access Control Lists on the core switch.
- Restricted management access.
- SSH-based device administration.
- BPDU Guard on endpoint access ports.
- Disabled unused switch ports.
- Guest network isolation.
- CCTV network isolation.
- Firewall logging and monitoring.
- Configuration backup procedures.

Internal traffic routed by the core switch
requires appropriate switch ACLs or an alternative
firewall-routed segmentation design.

## WAN Load Balancing and Failover

```mermaid
flowchart TD
    ISP1((ISP 1))
    ISP2((ISP 2))

    ISP1 --> FW[Sophos Firewall]
    ISP2 --> FW

    FW --> HEALTH[WAN Health Monitoring]
    HEALTH --> POLICY[SD-WAN Routing Policy]
    POLICY --> CORE[Core Switch]
    CORE --> LAN[Enterprise LAN]
```

The proposed dual-WAN design supports:

- Primary and secondary internet connections.
- WAN link health monitoring.
- Automatic ISP failover.
- Policy-based WAN routing.
- Optional traffic load balancing.

Dual ISP connectivity improves WAN resilience
but does not eliminate single points of failure
at the firewall or core switch.

## Network Verification Commands

```bash
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show spanning-tree
show interfaces status
show mac address-table
show cdp neighbors
show access-lists
show etherchannel summary
```

These are reference commands for Cisco IOS
network verification and troubleshooting.

## Network Testing Plan

| Test | Expected Result |
|---|---|
| Physical link verification | Interfaces operational |
| VLAN verification | Correct VLAN membership |
| Trunk verification | Required VLANs carried |
| Gateway connectivity | Successful permitted ping |
| Inter-VLAN routing | Authorised traffic permitted |
| DHCP verification | Correct IP configuration |
| Internet connectivity | Approved traffic successful |
| Guest isolation | Internal access blocked |
| WAN failover | Traffic uses available ISP |
| Management access | Authorised administrators only |

These are proposed acceptance tests, not recorded
results from a specific client deployment.

## Repository Structure

```text
enterprise-network-infrastructure-deployment/
├── README.md
├── LICENSE
├── architecture/
│   ├── network-topology.md
│   ├── dual-isp-topology.md
│   └── ip-addressing-plan.md
├── configs/
│   ├── core-switch.cfg
│   ├── access-switch-01.cfg
│   ├── access-switch-02.cfg
│   ├── access-switch-03.cfg
│   ├── access-switch-04.cfg
│   ├── dhcp-configuration.cfg
│   └── network-security-acls.cfg
├── firewall/
│   ├── sophos-firewall-configuration.md
│   ├── wan-load-balancing.md
│   └── firewall-security-rules.md
└── documentation/
    ├── implementation-guide.md
    ├── network-testing.md
    ├── troubleshooting-guide.md
    └── project-case-study.md
```

The repository structure represents the planned
documentation and configuration files.

## Skills Demonstrated

- Enterprise Network Engineering
- Network Infrastructure Design
- Cisco Routing and Switching
- Sophos Firewall Integration
- LAN and WAN Implementation
- VLAN Configuration
- Network Security
- Network Troubleshooting
- Structured Cabling
- Infrastructure Deployment
- Technical Project Documentation

## Future Enhancements

- Redundant core switches
- Firewall high availability
- HSRP or VRRP
- LACP and EtherChannel
- Dynamic routing using OSPF
- Site-to-site IPsec VPN
- Centralised network monitoring
- Ansible network automation
- Automated configuration backups

## Confidentiality and Disclaimer

This project is based on professional network
infrastructure experience.

The published configurations are reconstructed
reference examples and have not been validated
against specific production hardware.

No confidential client configurations, credentials,
public IP addresses or sensitive organisational
information are included.

## Author

Rotiba Oluwafemi David

Lead Network Engineer

Network Infrastructure | Cloud Technology |
Network Security | Data Centre Infrastructure

Heritage Worldwide Synergy Ltd
Enterprise network architecture and deployment documentation
