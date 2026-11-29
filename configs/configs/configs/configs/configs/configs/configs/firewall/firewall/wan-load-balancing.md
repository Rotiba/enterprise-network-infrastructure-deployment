# Sophos Dual ISP WAN Load Balancing and Failover

## 1. Project Objective

Implement redundant internet connectivity using two
independent internet service providers.

The architecture is designed to improve:

- Internet service availability
- Bandwidth utilisation
- Business continuity
- Automatic WAN failover
- Network resilience

## 2. WAN Architecture

```mermaid
flowchart TD
    ISP1["ISP 01 - Primary WAN"]
    ISP2["ISP 02 - Secondary WAN"]
    FW["Sophos Firewall"]
    CORE["Cisco Layer 3 Core Switch"]
    SW1["Staff Switch"]
    SW2["Administration Switch"]
    SW3["Server Switch"]
    SW4["CCTV and Wireless Switch"]

    ISP1 -->|Port2| FW
    ISP2 -->|Port3| FW
    FW -->|10.255.255.0/30| CORE
    CORE --> SW1
    CORE --> SW2
    CORE --> SW3
    CORE --> SW4
```

## 3. Example WAN IP Addressing

| Parameter | ISP 01 | ISP 02 |
|---|---|---|
| Interface | Port2 | Port3 |
| Zone | WAN | WAN |
| IP Address | 203.0.113.2 | 198.51.100.2 |
| Subnet Mask | 255.255.255.252 | 255.255.255.252 |
| Gateway | 203.0.113.1 | 198.51.100.1 |
| Gateway Name | ISP-01-GW | ISP-02-GW |
| Example Bandwidth | 100 Mbps | 100 Mbps |
| Gateway Type | Active | Active |
| Weight | 1 | 1 |

The WAN addresses are documentation-only IP addresses.
Replace them with actual ISP-assigned settings before
deployment.

## 4. WAN Interface Configuration

Navigate to:
Network > Interfaces

Configure Port2 with the ISP 01 addressing details.

Configure Port3 with the ISP 02 addressing details.

Verify both gateway connections independently.

## 5. WAN Link Manager

Navigate to:
Network > WAN Link Manager

Configure:

ISP-01-GW:
- Gateway Type: Active
- Weight: 1
- Gateway Monitoring: Enabled

ISP-02-GW:
- Gateway Type: Active
- Weight: 1
- Gateway Monitoring: Enabled

Both gateways participate in load balancing.

Equal weights provide an approximately equal
distribution of eligible connections.

## 6. Weighted Load Balancing

For unequal internet connections:

| ISP | Bandwidth | Weight | Target Share |
|---|---|---|---|
| ISP 01 | 200 Mbps | 2 | 66.7% |
| ISP 02 | 100 Mbps | 1 | 33.3% |

Weights influence connection distribution rather
than guaranteeing exact bandwidth utilisation.

## 7. Gateway Health Monitoring

Configure gateway failover monitoring.

Suggested monitoring targets:

- 1.1.1.1
- 8.8.8.8

Select supported monitoring methods and ensure
monitoring traffic uses the intended WAN gateway.

Where supported, configure multiple monitoring
conditions to avoid false failover events.

## 8. Automatic Failover

Normal operation:
- ISP 01 is available.
- ISP 02 is available.
- Eligible traffic is distributed across both links.

Failure scenario:
- ISP 01 becomes unavailable.
- Gateway monitoring detects the failure.
- ISP 01 is removed from eligible routing.
- New connections use ISP 02.

Recovery scenario:
- ISP 01 connectivity is restored.
- Gateway monitoring confirms availability.
- ISP 01 resumes participation in load balancing.

Existing sessions may require reconnection when
the public source IP address changes.

## 9. Active-Passive Alternative

For organisations requiring a dedicated backup link:

ISP-01-GW:
- Gateway Type: Active

ISP-02-GW:
- Gateway Type: Backup
- Activation: On configured primary gateway failure

This design uses ISP 02 primarily during an outage.

## 10. Optional SD-WAN Traffic Steering

Configure SD-WAN routes or profiles for
application-specific routing requirements.

Example policies:

| Traffic | Preferred Gateway | Backup |
|---|---|---|
| Business Applications | ISP 01 | ISP 02 |
| Voice and Video | ISP 01 | ISP 02 |
| Guest Internet | ISP 02 | ISP 01 |
| General Internet | Load Balanced | Available ISP |

Application-specific routes are optional and require
validation against the default WAN routing policy.

## 11. NAT Requirements

Configure masquerading for permitted outbound
traffic across both WAN interfaces.

Ensure firewall rules allow the intended traffic.

Verify that the translated source IP corresponds
to the selected outbound WAN interface.

## 12. Monitoring and Maintenance

- Monitor WAN gateway status.
- Review interface utilisation.
- Review firewall and routing logs.
- Monitor latency and packet loss.
- Maintain configuration backups.
- Perform controlled failover checks.

## 13. Architecture Limitations

Dual ISP connectivity reduces dependency on a
single internet provider.

It does not eliminate firewall, core switch,
power supply or shared ISP infrastructure failures.

Load balancing does not automatically combine both
ISP speeds into a single TCP connection.

This document represents an illustrative reference
configuration, not a production configuration export.

## Author

Rotiba Oluwafemi David
Lead Network Engineer
Heritage Worldwide Synergy Ltd
Sophos dual ISP WAN load balancing and automatic failover
