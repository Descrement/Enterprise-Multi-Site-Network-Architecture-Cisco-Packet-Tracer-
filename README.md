# Enterprise Multi-Site Network Architecture (Cisco Packet Tracer)

A high-availability, multi-site enterprise network simulation designed and implemented in Cisco Packet Tracer. This project models a corporate headquarters (HQ), a remote branch office, a DMZ server farm, and an ISP/WAN backbone with redundant Layer 2/Layer 3 architecture, dynamic routing, centralized management, and defense-in-depth security.

## Overview & Business Scenario

<Company Name> requires a scalable and fault-tolerant network connecting its main office (HQ) and a remote branch office over an untrusted WAN link.

**Key Design Objectives:**
- **High Availability:** Eliminate single points of failure at the access, distribution, and gateway layers.
- **Traffic Segmentation:** Isolate departments, servers, management traffic, and public-facing DMZ services.
- **Secure Remote & Inter-Site Access:** Encrypt branch-to-HQ traffic and restrict administrative access.
- **Operational Visibility:** Centralize authentication, logging, time synchronization, and monitoring.

## Topology Diagram

[assets/topology-overview.png]

*(Full editable diagram available in `topology/diagrams/logical-topology.drawio`)*

## IP Addressing & VLAN Plan

### VLAN Allocation (HQ)

| VLAN ID | Name | Subnet (VLSM) | Default Gateway (HSRP VIP) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `10` | `STAFF` | `10.10.10.0/24` | `10.10.10.1` | Employee workstations |
| `20` | `IT_ADMIN` | `10.10.20.0/26` | `10.10.20.1` | IT department & admin hosts |
| `30` | `SERVERS` | `10.10.30.0/26` | `10.10.30.1` | Internal DNS, AAA, Syslog, NTP |
| `40` | `DMZ` | `172.16.40.0/28` | `172.16.40.1` | Public Web/Mail servers |
| `99` | `MGMT` | `10.10.99.0/27` | `10.10.99.1` | Network device management (SVI) |

*(See full VLSM breakdown for Point-to-Point links, Loopbacks, and Branch subnets in `docs/01-ip-addressing-vlsm.md`)*

## Technologies & Features Implemented

### Layer 2 & Redundancy
- **Hierarchical Design:** Core / Distribution / Access architecture with dual uplinks.
- **EtherChannel (LACP):** Aggregated inter-switch links (`Port-channel1`, `Port-channel2`) for increased bandwidth and link redundancy.
- **Spanning Tree Hardening:** Rapid-PVST+ with deterministic Root Bridge placement, `PortFast`, `BPDU Guard`, and `Root Guard`.
- **Gateway Redundancy:** HSRP with per-VLAN load balancing and interface tracking (`track` / object decrement).

### Layer 3 & WAN Connectivity
- **Multi-Area OSPF:** Backbone `Area 0` with stub/totally stubby area for branch routing efficiency and explicit Router IDs.
- **Edge Routing & NAT:** Default route origination, PAT/NAT overload for outbound Internet access, and static NAT for DMZ services.
- **Inter-Site Connectivity:** Site-to-Site IPsec VPN (IKEv1/v2) encrypting HQ-to-Branch traffic across the simulated ISP.

### Security & Hardening
- **Firewalling:** Cisco ASA 5506-X / Zone-Based Firewall enforcing `INSIDE`, `OUTSIDE`, and `DMZ` security zones.
- **Access Layer Protection:** Port Security (sticky MAC, `restrict`/`shutdown`), DHCP Snooping, and Dynamic ARP Inspection (DAI).
- **Device Hardening:** SSHv2-only remote access, disabled unused ports, strong local fallback credentials, and login banners.
- **Centralized Services:** AAA (TACACS+/RADIUS), Syslog logging, NTP time synchronization, and SNMP monitoring.

## Verification & Failover Testing

| Test Case | Action Taken | Expected Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Gateway Failover** | Shut down active HSRP distribution interface | Standby router assumes Active role; minimal packet loss | Pass | `assets/hsrp-failover-proof.png` |
| **Link Aggregation** | Disconnect one physical member of LACP bundle | Port-channel remains `UP` with zero routing drop | Pass | `logs/show-outputs/etherchannel-summary.txt` |
| **VPN Encryption** | Ping from HQ Staff to Branch LAN | `encaps`/`decaps` counters increment on IPsec SA | Pass | `assets/vpn-tunnel-up.png` |
| **Layer 2 Security** | Connect rogue DHCP server / unauthorized MAC | Untrusted port drops DHCP offer / triggers err-disable | Pass | `docs/04-verification-failover-report.md` |

## How to Run This Lab

1. Install **Cisco Packet Tracer 8.2+** (or newer).
2. Clone this repository:
   ```bash
   git clone [https://github.com/Descrement/](https://github.com/Descrement/)<repo-name>.git
   ```
3. Open `topology/enterprise-hq-branch-final.pkt`.
4. Wait ~60 seconds (or use **Fast Forward Time**) for STP, LACP, OSPF, and HSRP to converge.
5. Verify device credentials and test cases using `docs/04-verification-failover-report.md`.

## Known Limitations

Because this project runs in **Cisco Packet Tracer** (simulation environment), some production-grade enterprise features are not fully supported or behave with simplified syntax compared to real Cisco IOS/IOS-XE or GNS3/EVE-NG:
- Full BGP policy control (`route-map`, advanced `local-preference`, `AS-path` prepending) is limited.
- MPLS, VXLAN/EVPN, and full-featured DMVPN are not supported.
- Live packet inspection uses Packet Tracer Simulation Mode rather than raw Wireshark PCAP capture on physical/virtual interfaces.

## Repository Structure

- `topology/` — Final `.pkt` simulation file and editable diagrams.
- `configs/` — Exported CLI configurations organized by site and device role.
- `docs/` — VLSM plan, security matrix, and failover documentation.
- `logs/` — Raw `show` command outputs verifying protocol states.
- `assets/` — Topology images and verification screenshots.
