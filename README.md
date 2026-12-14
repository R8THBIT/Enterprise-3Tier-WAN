# 3-Tier WAN Design for XYZ Accounting Firm

A Cisco Packet Tracer project that designs and simulates a **three-tier campus network** for the XYZ Accounting Firm headquarters, connected to **two remote branches** over a routed serial WAN running **single-area OSPF**.

> **Course:** CCNA 313 – Scaling Networks<br>
> **Network Design Proposal 3** · Eastern Visayas State University, College of Engineering, IT Department<br>
> **Author:** Ruby A. Recto (BSIT 3F) · **Instructor:** Jude Allan A. Urmeneta · December 2025

![Network topology](docs/topology.png)

---

## Contents

- [Overview](#overview)
- [Goals](#goals)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [VLAN Table](#vlan-table)
- [Addressing Table](#addressing-table)
- [Layer 2 Design](#layer-2-design)
- [Layer 3 Design](#layer-3-design)
- [Network Services](#network-services)
- [Device Inventory](#device-inventory)
- [Repository Structure](#repository-structure)
- [How to Open and Test](#how-to-open-and-test)

---

## Overview

The HQ campus is built in three layers (core, distribution, access) with VLANs, VTP, DTP, Rapid PVST+ and LACP EtherChannel. The HQ core routers connect to the branch routers over point-to-point /30 serial links, and every router and multilayer switch joins one OSPF area so all sites can reach each other.

Accounting, HR, Admin/IT, servers, management and each branch's staff sit in their own VLAN and subnet, which keeps traffic separated and makes the network easier to secure, grow and troubleshoot.

## Goals

| Category | Objective |
|---|---|
| **Connectivity** | Reliable IP connectivity between HQ and two remote branches over a single-area OSPF WAN. |
| **Scalability** | A three-tier architecture with VLANs and EtherChannel that supports future growth. |
| **Performance** | A routed core and EtherChannel uplinks between access, distribution and core. |
| **Manageability** | Centralized VLANs through VTP and a dedicated management VLAN 99. |
| **Security** | Separate VLANs and subnets for Accounting, HR, Admin, servers, management and branch staff. |

## Architecture

```
                    ┌──────────┐                    ┌──────────┐
                    │  B1Rtr   │                    │  B2Rtr   │
                    └────┬─────┘                    └────┬─────┘
                Serial /30│                    Serial /30│
                    ┌────┴──────┐              ┌─────────┴─┐
                    │HQ-CoreRtr1│              │HQ-CoreRtr2│        CORE
                    └────┬──────┘              └─────┬─────┘
                  Routed /30 └─────┐      ┌──────────┘ Routed /30
                                ┌──┴──────┴──┐
                                │ HQ-CoreSw  │  (L3 switch, SVIs, OSPF)
                                └──┬──────┬──┘
                           Po1 (LACP)    Po2 (LACP)
                          ┌────────┴┐   ┌┴────────┐
                          │HQ-DistSw1│   │HQ-DistSw2│                 DISTRIBUTION
                          └─┬─────┬──┘   └──┬─────┬─┘
                         Po3│  Po4└────┬────┘Po5  │Po6
                          ┌─┴──────────┴┐  ┌─────┴───────┐
                          │HQ-AccessSw1 │  │HQ-AccessSw2 │            ACCESS
                          └─────────────┘  └─────────────┘
                     (Po3 + Po5 → AccessSw1, Po4 + Po6 → AccessSw2)
```

- **Core layer** – `HQ-CoreSw` (Catalyst 3650) routes between the HQ VLANs and connects over routed /30 links to `HQ-CoreRtr1` and `HQ-CoreRtr2`. Each core router has a serial WAN link to one branch.
- **Distribution layer** – `HQ-DistSw1` and `HQ-DistSw2` (Catalyst 3560) collect the access uplinks, trunk all VLANs to the core and host the server farm.
- **Access layer** – `HQ-AccessSw1` and `HQ-AccessSw2` (Catalyst 2960) connect user PCs. Each access switch has an EtherChannel to **both** distribution switches. Each branch has one 2960 access switch behind its router.

## Technologies Used

| Area | Technology |
|---|---|
| Segmentation | 802.1Q VLANs, management VLAN 99 (also the trunk native VLAN) |
| VLAN propagation | VTP v1, domain `XYZ` (`HQ-CoreSw` as server, distribution and access switches as clients) |
| Trunking | DTP / static 802.1Q trunks |
| Loop prevention | Rapid PVST+, PortFast, BPDU Guard on edge ports |
| Link aggregation | EtherChannel with LACP (`mode active`), 6 port-channels |
| Routing | Inter-VLAN routing on SVIs, OSPF process 1, area 0 |
| WAN | Point-to-point serial links with /30 subnets |
| Services | DHCP (with `ip helper-address` relay), DNS, file server |
| Tool | Cisco Packet Tracer 8.2.2 |

## VLAN Table

| VLAN ID | Name | Network | Gateway |
|---|---|---|---|
| 10 | HQ-ACCT | 192.168.10.0/24 | 192.168.10.1 (HQ-CoreSw) |
| 20 | HQ-HR | 192.168.20.0/24 | 192.168.20.1 (HQ-CoreSw) |
| 30 | HQ-ADMIN | 192.168.30.0/24 | 192.168.30.1 (HQ-CoreSw) |
| 50 | HQ-SERVERS | 192.168.50.0/24 | 192.168.50.1 (HQ-CoreSw) |
| 99 | HQ-MGMT | 192.168.99.0/24 | 192.168.99.1 (HQ-CoreSw) |
| 110 | B1-STAFF | 192.168.110.0/24 | 192.168.110.1 (B1Rtr) |
| 120 | B2-STAFF | 192.168.120.0/24 | 192.168.120.1 (B2Rtr) |

## Addressing Table

### Point-to-point links

| Link | Subnet | Side A | Side B |
|---|---|---|---|
| HQ-CoreSw ↔ HQ-CoreRtr1 | 10.0.0.0/30 | HQ-CoreSw Gi1/0/23 – 10.0.0.2 | HQ-CoreRtr1 G0/0 – 10.0.0.1 |
| HQ-CoreSw ↔ HQ-CoreRtr2 | 10.0.0.4/30 | HQ-CoreSw Gi1/0/24 – 10.0.0.6 | HQ-CoreRtr2 G0/0 – 10.0.0.5 |
| HQ-CoreRtr1 ↔ B1Rtr | 10.0.0.8/30 | HQ-CoreRtr1 S0/0/1 – 10.0.0.9 (DCE) | B1Rtr S0/0/0 – 10.0.0.10 |
| HQ-CoreRtr2 ↔ B2Rtr | 10.0.0.12/30 | HQ-CoreRtr2 S0/0/1 – 10.0.0.13 (DCE) | B2Rtr S0/0/0 – 10.0.0.14 |

### Devices and hosts

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| B1Rtr | G0/0 (to B1Sw) | 192.168.110.1 | 255.255.255.0 | N/A |
| B2Rtr | G0/0 (to B2Sw) | 192.168.120.1 | 255.255.255.0 | N/A |
| HQ-DistSw1 | VLAN 99 | 192.168.99.21 | 255.255.255.0 | 192.168.99.1 |
| HQ-DistSw2 | VLAN 99 | 192.168.99.22 | 255.255.255.0 | 192.168.99.1 |
| HQ-AccessSw1 | VLAN 99 | 192.168.99.11 | 255.255.255.0 | 192.168.99.1 |
| HQ-AccessSw2 | VLAN 99 | 192.168.99.12 | 255.255.255.0 | 192.168.99.1 |
| B1Sw | VLAN 110 | 192.168.110.2 | 255.255.255.0 | 192.168.110.1 |
| B2Sw | VLAN 120 | 192.168.120.2 | 255.255.255.0 | 192.168.120.1 |
| FileSrv | NIC | 192.168.50.10 | 255.255.255.0 | 192.168.50.1 |
| DHCP/DNSSrv | NIC | 192.168.50.11 | 255.255.255.0 | 192.168.50.1 |
| Accounting1 | NIC | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| Accounting2 | NIC | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| HR | NIC | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| Admin | NIC | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| B1-Staff1 | NIC | 192.168.110.11 | 255.255.255.0 | 192.168.110.1 |
| B1-Staff2 | NIC | 192.168.110.12 | 255.255.255.0 | 192.168.110.1 |
| B2-Staff1 | NIC | 192.168.120.11 | 255.255.255.0 | 192.168.120.1 |
| B2-Staff2 | NIC | 192.168.120.12 | 255.255.255.0 | 192.168.120.1 |

## Layer 2 Design

### EtherChannel (LACP)

All bundles are 802.1Q trunks with native VLAN 99.

| Port-channel | Between | Member ports |
|---|---|---|
| Po1 | HQ-CoreSw ↔ HQ-DistSw1 | CoreSw Gi1/0/1–2 · DistSw1 Gi0/1–2 |
| Po2 | HQ-CoreSw ↔ HQ-DistSw2 | CoreSw Gi1/0/3–4 · DistSw2 Gi0/1–2 |
| Po3 | HQ-DistSw1 ↔ HQ-AccessSw1 | DistSw1 Fa0/3–4 · AccessSw1 Fa0/1–2 |
| Po4 | HQ-DistSw1 ↔ HQ-AccessSw2 | DistSw1 Fa0/5–6 · AccessSw2 Fa0/1–2 |
| Po5 | HQ-DistSw2 ↔ HQ-AccessSw1 | DistSw2 Fa0/3–4 · AccessSw1 Fa0/3–4 |
| Po6 | HQ-DistSw2 ↔ HQ-AccessSw2 | DistSw2 Fa0/5–6 · AccessSw2 Fa0/3–4 |

### Rapid PVST+ root placement

Root bridge duties are split between the two distribution switches so both uplinks carry traffic:

| VLANs | Primary root (priority 24576) | Secondary root (priority 28672) |
|---|---|---|
| 1, 10, 20, 30 | HQ-DistSw1 | HQ-DistSw2 |
| 50, 99, 110, 120 | HQ-DistSw2 | HQ-DistSw1 |

### Access ports

- **HQ-AccessSw1 / HQ-AccessSw2:** Fa0/10–14 → VLAN 10, Fa0/15–19 → VLAN 20, Fa0/20–24 → VLAN 30 (with small per-switch variations for the connected PCs), with PortFast on all edge ports and BPDU Guard on the PC ports.
- **Server farm:** Fa0/10 on each distribution switch is an access port in VLAN 50.
- **Branches:** Fa0/1–2 on B1Sw (VLAN 110) and B2Sw (VLAN 120).

## Layer 3 Design

- `HQ-CoreSw` has `ip routing` enabled and acts as the default gateway for VLANs 10, 20, 30, 50 and 99 through its SVIs.
- `B1Rtr` and `B2Rtr` are the gateways for their branch VLANs on G0/0.
- **OSPF process 1, area 0** runs on:
  - `HQ-CoreSw` – all HQ VLAN subnets plus 10.0.0.0/30 and 10.0.0.4/30
  - `HQ-CoreRtr1` – 10.0.0.0/30 and 10.0.0.8/30
  - `HQ-CoreRtr2` – 10.0.0.4/30 and 10.0.0.12/30
  - `B1Rtr` – 10.0.0.8/30 and 192.168.110.0/24
  - `B2Rtr` – 10.0.0.12/30 and 192.168.120.0/24

## Network Services

| Server | IP | Role |
|---|---|---|
| DHCP/DNSSrv | 192.168.50.11 | DHCP pools for every user VLAN, DNS (`filesrv.xyz.com` → 192.168.50.10) |
| FileSrv | 192.168.50.10 | File server |

DHCP pools (addresses handed out from `.50` upward, DNS server 192.168.50.11):

| Pool | Network | Default gateway |
|---|---|---|
| Accounting | 192.168.10.0/24 | 192.168.10.1 |
| HR | 192.168.20.0/24 | 192.168.20.1 |
| Admin | 192.168.30.0/24 | 192.168.30.1 |
| Branch1 | 192.168.110.0/24 | 192.168.110.1 |
| Branch2 | 192.168.120.0/24 | 192.168.120.1 |

Requests from other subnets reach the server through `ip helper-address 192.168.50.11` on the HQ-CoreSw SVIs (VLANs 10, 20, 30) and on the G0/0 interfaces of B1Rtr and B2Rtr.

## Device Inventory

| Location | Devices |
|---|---|
| Network Backbone Room | 2× Router 2911 (HQ-CoreRtr1, HQ-CoreRtr2) · 1× Multilayer Switch 3650-24PS (HQ-CoreSw) · 2× Multilayer Switch 3560-24PS (HQ-DistSw1, HQ-DistSw2) · 2× Server-PT (DHCP/DNSSrv, FileSrv) |
| Hallway | 1× Switch 2960-24TT (HQ-AccessSw2) |
| Accounting Room | 1× Switch 2960-24TT (HQ-AccessSw1) · 2× PC-PT (Accounting1, Accounting2) |
| HR Room | 1× PC-PT (HR) |
| Admin Room | 1× PC-PT (Admin) |
| Branch 1 | 1× Router 2911 (B1Rtr) · 1× Switch 2960-24TT (B1Sw) · 2× PC-PT (B1-Staff1, B1-Staff2) |
| Branch 2 | 1× Router 2911 (B2Rtr) · 1× Switch 2960-24TT (B2Sw) · 2× PC-PT (B2-Staff1, B2-Staff2) |

## Repository Structure

```
.
├── README.md
├── Recto_Proposal3_XYZAccountingFirm.pkt   # Cisco Packet Tracer file
├── Proposal3.docx                          # Full written design proposal
└── docs/
    └── topology.png                        # Topology / floor plan screenshot
```

## How to Open and Test

1. Install **Cisco Packet Tracer 8.2** or later (free through [Cisco Networking Academy](https://www.netacad.com/)).
2. Clone the repository and open `Recto_Proposal3_XYZAccountingFirm.pkt`.
3. Wait for the switches to finish converging (or press **Fast Forward Time** a few times) until all link lights are green.
4. Check the network from the device CLIs:

   ```text
   show vlan brief
   show vtp status
   show etherchannel summary
   show interfaces trunk
   show spanning-tree vlan 10
   show ip ospf neighbor
   show ip route ospf
   ```

5. Test reachability from the PCs (Desktop → Command Prompt):

   ```text
   ping 192.168.50.10        # HQ PC → file server
   ping 192.168.110.11       # HQ PC → Branch 1 staff
   ping 192.168.120.11       # Branch 1 → Branch 2 (through HQ)
   ping filesrv.xyz.com      # DNS lookup
   ```

6. Test redundancy: shut down one member of an EtherChannel, or one distribution uplink, and confirm the pings still succeed.

---

*Academic project for CCNA 313 – Scaling Networks, Eastern Visayas State University.*
