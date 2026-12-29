<img width="448" height="400" alt="topology-overview" src="https://github.com/user-attachments/assets/2c3ddb54-b75b-425c-9b3e-271f52008a95" />
# Enterprise Multi-Site Network Architecture (Cisco Packet Tracer)

A high-availability, multi-site enterprise network simulation designed and implemented in **Cisco Packet Tracer 8.2+**. This project models **PT Nusantara Logistik**—connecting a corporate headquarters (HQ), a regional branch office (`Branch 1`), a public-facing DMZ server farm, and an ISP/WAN backbone with redundant Layer 2/Layer 3 architecture, dynamic routing, centralized management, and defense-in-depth security.

## Overview & Business Scenario

**PT Nusantara Logistik** requires a scalable, fault-tolerant network connecting its Headquarters (data center & internal services), Branch Office 1 (regional operations), and public-facing web/mail servers in a DMZ over an untrusted ISP/WAN backbone.

**Key Design Objectives:**
- **High Availability:** Eliminate single points of failure at the access, distribution, and gateway layers using **4-link LACP EtherChannel**, **Rapid-PVST+**, and **HSRP**.
- **Defense-in-Depth Segmentation:** Isolate internal departments, servers, management traffic, guest users, and DMZ services using VLANs and a **Cisco ASA 5506-X** firewall (`INSIDE`, `DMZ`, `OUTSIDE`).
- **Secure Inter-Site Connectivity:** Encrypt HQ-to-Branch traffic across the simulated public ISP using a **Site-to-Site IPsec VPN** on `HQ-EDGE-R1` and `BR1-R1`, while `HQ-EDGE-R1` handles **NAT/PAT** and static NAT for DMZ.
- **Operational Visibility:** Centralize SSH authentication via **AAA (TACACS+/RADIUS)**, time synchronization via **NTP**, and logging/monitoring via **Syslog/SNMP**.

## Topology Diagram

[assets/topology-overview.png]

<details>
<summary>View Logical Architecture Diagram (Mermaid)</summary>

```mermaid
flowchart TB
    INET["INET-SERVER (198.51.100.10)"] --> ISP["ISP-R1 (WAN Backbone)"]
    ISP <-->|203.0.113.0/30| EDGE["HQ-EDGE-R1 (NAT & IPsec VPN)"]
    ISP <-->|203.0.113.4/30| BRR["BR1-R1 (Branch Edge)"]

    EDGE <-->|"OUTSIDE (10.10.255.0/30)"| ASA["HQ-FW-ASA1 (ASA 5506-X)"]
    ASA <-->|"DMZ (172.16.40.0/28)"| DMZSW["HQ-DMZ-SW1"]
    DMZSW --> DMZSRV["DMZ-WEB1, DMZ-MAIL1 & DMZ_ADMIN"]

    ASA <-->|"INSIDE (10.10.254.0/29)"| DA["HQ-DA-SW1 (Transit Switch)"]
    DA --- D1["HQ-DIST-SW1 (L3 / HSRP)"]
    DA --- D2["HQ-DIST-SW2 (L3 / HSRP)"]

    D1 <-->|"4-Link LACP Po1 (Trunk)"| D2
    D1 --- ACC1["HQ-ACC-SW1"]
    D2 --- ACC1
    D1 --- ACC2["HQ-ACC-SW2"]
    D2 --- ACC2

    ACC1 --- USERS1["STAFF (V10) & IT_ADMIN (V20)"]
    ACC2 --- SRVS["SRV-DNS-DHCP, SRV-AAA (V30) & ACC_ADMIN (V99)"]

    BRR --- BRSW["BR1-SW1"]
    BRSW --- BREND["BR1_STAFF (V110), BR1_GUEST (V120) & BR1_MGMT (V199)"]
```

</details>

## Device Inventory

| Location / Zone | Hostname | Packet Tracer Model | Primary Role |
| :--- | :--- | :--- | :--- |
| **ISP / WAN** | `ISP-R1` | Router 2911 | Simulated ISP backbone & Internet routing |
| **ISP / WAN** | `INET-SERVER` | Server-PT | Simulated public external server (`198.51.100.10`) |
| **HQ Edge** | `HQ-EDGE-R1` | Router 2911 | NAT/PAT, DMZ Static NAT, & IPsec VPN peer |
| **HQ Security** | `HQ-FW-ASA1` | ASA 5506-X | Stateful firewall separating `INSIDE`, `OUTSIDE`, `DMZ` |
| **HQ Transit** | `HQ-DA-SW1` | Switch 2960-24TT | L2 transit switch connecting ASA `INSIDE` to both distribution switches |
| **HQ DMZ** | `HQ-DMZ-SW1` | Switch 2960-24TT | DMZ access switch |
| **HQ DMZ Hosts** | `DMZ-WEB1`, `DMZ-MAIL1`, `DMZ_ADMIN` | Server-PT / PC-PT | Public Web/Mail servers & dedicated DMZ admin host |
| **HQ Distribution** | `HQ-DIST-SW1` | Switch 3650-24PS | Collapsed Core/Dist, OSPF Area 0, HSRP Active (V10/30/99) |
| **HQ Distribution** | `HQ-DIST-SW2` | Switch 3650-24PS | Collapsed Core/Dist, OSPF Area 0, HSRP Active (V20) |
| **HQ Access** | `HQ-ACC-SW1`, `HQ-ACC-SW2` | Switch 2960-24TT | Dual-uplink L2 access, Port Security, DHCP Snooping, DAI |
| **HQ Users & Servers** | `STAFF`, `IT_ADMIN`, `ACC_ADMIN` | PC-PT | Representative end-user, IT admin, and management test hosts |
| **HQ Servers** | `SRV-DNS-DHCP`, `SRV-AAA` | Server-PT | Internal DNS/DHCP, TACACS+/RADIUS, Syslog, NTP, SNMP |
| **Branch 1** | `BR1-R1` | Router 2911 | Branch gateway, DHCP, OSPF Area 1 (Stub), IPsec VPN peer |
| **Branch 1** | `BR1-SW1` | Switch 2960-24TT | Branch access switch |
| **Branch 1 Hosts** | `BR1_STAFF`, `BR1_GUEST`, `BR1_MGMT` | PC-PT | Branch Staff, Guest isolation, and Management test hosts |

*Architecture Note:* Offloading NAT/PAT and IPsec VPN to `HQ-EDGE-R1` while dedicating `HQ-FW-ASA1` to stateful `INSIDE`/`DMZ`/`OUTSIDE` zone filtering ensures clean separation of duties and greater stability in Cisco Packet Tracer. `HQ-DA-SW1` acts as a Layer 2 transit bridge so `HQ-FW-ASA1` (`INSIDE`), `HQ-DIST-SW1`, and `HQ-DIST-SW2` share the `10.10.254.0/29` transit subnet cleanly.

## IP Addressing & VLSM Plan

All internal and DMZ networks use RFC 1918 private blocks (`10.10.0.0/16`, `10.20.0.0/16`, `172.16.40.0/28`), while simulated public links use RFC 5737 documentation blocks (`203.0.113.0/24`, `198.51.100.0/24`).

### HQ VLAN & Server Allocation

| VLAN | Name | Subnet (VLSM) | Usable Range | Gateway / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `10` | `STAFF` | `10.10.10.0/24` | `.1` – `.254` | HSRP `.1`, DIST1 `.2`, DIST2 `.3`, DHCP `.10`–`.250` |
| `20` | `IT_ADMIN` | `10.10.20.0/26` | `.1` – `.62` | HSRP `.1`, DIST1 `.2`, DIST2 `.3`, DHCP `.10`–`.60` |
| `30` | `SERVERS` | `10.10.30.0/26` | `.1` – `.62` | HSRP `.1`, `SRV-DNS-DHCP` `.10`, `SRV-AAA` `.11` |
| `40` | `DMZ` | `172.16.40.0/28` | `.1` – `.14` | ASA DMZ `.1`, `DMZ-WEB1` `.10`, `DMZ-MAIL1` `.11`, `DMZ_ADMIN` `.12` |
| `99` | `MGMT` | `10.10.99.0/27` | `.1` – `.30` | HSRP `.1`, DIST1 `.2`, DIST2 `.3`, ACC1 `.4`, ACC2 `.5`, `ACC_ADMIN` `.10` |
| `999` | `UNUSED` | — | — | Parking VLAN for disabled/unused switchports (`shutdown`) |

### Branch 1 VLAN Allocation

| VLAN | Name | Subnet (VLSM) | Usable Range | Gateway / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `110` | `BR1_STAFF` | `10.20.10.0/25` | `.1` – `.126` | `BR1-R1` `.1`, DHCP `.10`–`.120` |
| `120` | `BR1_GUEST` | `10.20.20.0/26` | `.1` – `.62` | `BR1-R1` `.1`, DHCP `.10`–`.60` (blocked to HQ via ACL) |
| `199` | `BR1_MGMT` | `10.20.99.0/28` | `.1` – `.14` | `BR1-R1` `.1`, `BR1-SW1` `.2`, `BR1_MGMT` PC `.10` |

### Transit Links, WAN & Loopbacks

| Segment / Link | Subnet (VLSM) | Subnet Mask | Device IP Assignment |
| :--- | :--- | :--- | :--- |
| **HQ INSIDE (ASA ↔ DA ↔ DIST)** | `10.10.254.0/29` | `255.255.255.248` | ASA `.1`, `HQ-DIST-SW1` `.2`, `HQ-DIST-SW2` `.3` |
| **HQ OUTSIDE (EDGE ↔ ASA)** | `10.10.255.0/30` | `255.255.255.252` | `HQ-EDGE-R1` `.1`, ASA `.2` |
| **WAN HQ ↔ ISP** | `203.0.113.0/30` | `255.255.255.252` | `ISP-R1` `.1`, `HQ-EDGE-R1` `.2` |
| **WAN BR1 ↔ ISP** | `203.0.113.4/30` | `255.255.255.252` | `ISP-R1` `.5`, `BR1-R1` `.6` |
| **Simulated Internet** | `198.51.100.0/28` | `255.255.255.240` | `ISP-R1` `.1`, `INET-SERVER` `.10` |
| **Loopbacks (OSPF RID)** | `/32` per router | `255.255.255.255` | EDGE `1.1.1.1`, DIST1 `2.2.2.1`, DIST2 `2.2.2.2`, BR1 `3.3.3.1` |

## Technologies & Features Implemented

### Layer 2 & Redundancy
- **Hierarchical Design:** Collapsed Core/Distribution (`HQ-DIST-SW1`, `HQ-DIST-SW2`) + dual-uplink Access switches (`HQ-ACC-SW1`, `HQ-ACC-SW2`).
- **EtherChannel (LACP):** 4-link aggregated inter-distribution bundle (`Port-channel1`) for increased bandwidth, balanced hashing, and link redundancy.
- **Spanning Tree Hardening:** Rapid-PVST+ with deterministic Root Bridge placement (`DIST-SW1` primary for V10/30/99; `DIST-SW2` primary for V20), `PortFast`, `BPDU Guard`, and `Root Guard`.
- **Gateway Redundancy:** HSRP with per-VLAN active/standby load balancing and interface tracking.

### Layer 3 & WAN Connectivity
- **Multi-Area OSPF:** Backbone `Area 0` across `HQ-EDGE-R1`, `HQ-DIST-SW1`, and `HQ-DIST-SW2` with `default-information originate` from the edge router.
- **NAT & Inter-Site VPN:** PAT/NAT overload for outbound Internet access, static NAT for DMZ services, and **Site-to-Site IPsec VPN** between `HQ-EDGE-R1` and `BR1-R1` (interesting traffic: `10.10.0.0/16` ↔ `10.20.10.0/25`, excluded from NAT via NAT exemption ACL).

### Security & Hardening
- **Firewalling:** `HQ-FW-ASA1` enforcing stateful traffic policies across `INSIDE`, `DMZ`, and `OUTSIDE` security zones.
- **Access Layer Protection:** Port Security (sticky MAC), DHCP Snooping, and Dynamic ARP Inspection (DAI).
- **Device Hardening:** SSHv2-only remote access, unused switchports parked in `VLAN 999 (UNUSED)` and set to `shutdown`, login banners, and strict ACL separation for `BR1_GUEST` (`10.20.20.0/26`).
- **Centralized Services:** AAA (TACACS+/RADIUS), Syslog logging, NTP synchronization, and SNMP monitoring on `SRV-AAA` (`10.10.30.11`).

## Verification & Failover Testing

| Test Case | Action Taken | Expected Result | Status | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **HSRP Gateway Failover** | Shut down active `HQ-DIST-SW1` VLAN SVI | `HQ-DIST-SW2` assumes Active role; minimal packet loss | Pending | `assets/hsrp-failover-proof.png` |
| **LACP Resilience** | Disconnect physical member(s) of 4-link `Po1` | `Port-channel1` stays `UP` with zero drop | Pending | `logs/show-outputs/etherchannel-summary.txt` |
| **IPsec VPN Encryption** | Ping from `STAFF` (`10.10.10.x`) to `BR1_STAFF` (`10.20.10.x`) | `encaps`/`decaps` counters increment on IPsec SA | Pending | `assets/vpn-tunnel-up.png` |
| **Guest Isolation & DMZ** | Ping from `BR1_GUEST` to HQ LAN; browse `DMZ-WEB1` from `INET-SERVER` | Guest blocked; DMZ HTTP reachable via static NAT | Pending | `docs/04-verification-failover-report.md` |
| **Layer 2 Security** | Attach rogue DHCP server / unauthorized MAC | Untrusted port drops DHCP offer / triggers err-disable | Pending | `docs/04-verification-failover-report.md` |

## How to Run This Lab

1. Install **Cisco Packet Tracer 8.2+** (or newer).
2. Clone this repository:
   ```bash
   git clone [https://github.com/Descrement/](https://github.com/Descrement/)<repo-name>.git
   ```
3. Open `topology/enterprise-hq-branch-final.pkt`.
4. Wait ~60 seconds (or click **Fast Forward Time**) for STP, LACP, OSPF, and HSRP to converge.
5. Follow the verification matrix in `docs/04-verification-failover-report.md` to test failover and VPN status.

## Known Limitations

Because this project runs in **Cisco Packet Tracer** (simulation environment), some production-grade enterprise features are simplified or unsupported compared to real Cisco IOS/IOS-XE or GNS3/EVE-NG:
- Full BGP policy control (`route-map`, advanced `local-preference`, `AS-path` prepending) is limited.
- MPLS, VXLAN/EVPN, and full-featured DMVPN are not supported.
- Live packet inspection relies on Packet Tracer Simulation Mode rather than raw PCAP captures from physical/virtual interfaces.

## Repository Structure

```text
enterprise-multi-site-network/
├── README.md
├── topology/
│   ├── enterprise-hq-branch-final.pkt
│   └── diagrams/
├── configs/
│   ├── hq/
│   ├── branch/
│   └── isp/
├── docs/
│   ├── 01-ip-addressing-vlsm.md
│   ├── 02-vlan-stp-hsrp-plan.md
│   ├── 03-security-policy-acl.md
│   └── 04-verification-failover-report.md
├── logs/
│   ├── show-outputs/
│   └── failover-tests/
└── assets/
    └── topology-overview.png
```
