# Sophos Enterprise Firewall Configuration

## 1. Project Overview

Enterprise firewall reference architecture based on
network infrastructure deployment experience in Nigeria.

Organisation: Heritage Worldwide Synergy Ltd
Role: Lead Network Engineer
Firewall Vendor: Sophos
Deployment Type: Dual WAN Enterprise Gateway
Configuration Status: Reconstructed Reference Design

## 2. Firewall Interface Configuration

| Interface | Zone | IP Address | Purpose |
|---|---|---|---|
| Port1 | LAN | 10.255.255.1/30 | Core Switch |
| Port2 | WAN | ISP Assigned | Primary ISP |
| Port3 | WAN | ISP Assigned | Secondary ISP |

Core Switch IP: 10.255.255.2/30

Configure interfaces under:
Network > Interfaces

## 3. Network Objects

Navigate to:
Hosts and Services > IP Host

Create the following network objects:

| Object Name | Network |
|---|---|
| STAFF-NET | 192.168.10.0/24 |
| ADMIN-NET | 192.168.20.0/24 |
| SERVER-NET | 192.168.30.0/24 |
| CCTV-NET | 192.168.40.0/24 |
| CORPORATE-WIFI | 192.168.50.0/24 |
| GUEST-WIFI | 192.168.60.0/24 |
| MANAGEMENT-NET | 192.168.99.0/24 |

## 4. Static Routing Configuration

Navigate to:
Routing > Static Routes

| Destination | Next Hop | Interface |
|---|---|---|
| 192.168.10.0/24 | 10.255.255.2 | Port1 |
| 192.168.20.0/24 | 10.255.255.2 | Port1 |
| 192.168.30.0/24 | 10.255.255.2 | Port1 |
| 192.168.40.0/24 | 10.255.255.2 | Port1 |
| 192.168.50.0/24 | 10.255.255.2 | Port1 |
| 192.168.60.0/24 | 10.255.255.2 | Port1 |
| 192.168.99.0/24 | 10.255.255.2 | Port1 |

These routes provide return connectivity from the
firewall to the internal enterprise VLANs.

## 5. Firewall Security Policies

Navigate to:
Rules and Policies > Firewall Rules

| Priority | Source | Destination | Service | Action |
|---|---|---|---|---|
| 1 | CCTV-NET | WAN | Any | Deny |
| 2 | GUEST-WIFI | WAN | DNS, HTTP, HTTPS | Allow |
| 3 | STAFF-NET | WAN | Approved Services | Allow |
| 4 | ADMIN-NET | WAN | Approved Services | Allow |
| 5 | CORPORATE-WIFI | WAN | Approved Services | Allow |
| 6 | SERVER-NET | WAN | Approved Updates | Allow |
| 7 | MANAGEMENT-NET | WAN | Approved Services | Allow |
| 8 | WAN | LAN | Any | Deny |
| 9 | Any | Any | Any | Deny |

Enable logging for relevant firewall rules.

## 6. Source NAT Configuration

Navigate to:
Rules and Policies > NAT Rules

Rule Name: ENTERPRISE-INTERNET-SNAT

Original Source:
- STAFF-NET
- ADMIN-NET
- SERVER-NET
- CORPORATE-WIFI
- GUEST-WIFI
- MANAGEMENT-NET

Original Destination: Any
Original Service: Any
Translated Source: MASQ
Translated Destination: Original
Translated Service: Original
Inbound Interface: Port1
Outbound Interfaces: Port2 and Port3

Apply NAT only to permitted outbound connections.

## 7. Threat Protection

Recommended security controls:

- Intrusion Prevention System (IPS)
- Malware scanning
- Application control
- Web filtering
- Firewall event logging
- Restricted administrative access
- Multi-factor authentication
- Regular firmware updates
- Encrypted configuration backups

Apply security profiles according to organisational
requirements and available Sophos subscriptions.

## 8. Administrative Access

- Disable administrative access from WAN interfaces.
- Restrict HTTPS and SSH to authorised administrators.
- Use Local Service ACL exception rules where required.
- Enable multi-factor authentication.
- Do not publish credentials or production backups.

## 9. Verification

- Confirm WAN interface connectivity.
- Verify static routes.
- Ping the core switch transit IP.
- Verify permitted internet access.
- Confirm source NAT operation.
- Review firewall logs.
- Confirm unsolicited WAN traffic is blocked.

## 10. Design Limitations

Inter-VLAN routing takes place on the Cisco core switch.

Traffic routed directly between internal VLANs does
not normally traverse the Sophos firewall.

Core switch ACLs or a revised firewall-based routing
architecture are required for internal VLAN isolation.

This configuration is a reference design and has not
been validated against a live production firewall.

## Author

Rotiba Oluwafemi David
Lead Network Engineer
Heritage Worldwide Synergy Ltd
Sophos enterprise firewall routing NAT and security policies
