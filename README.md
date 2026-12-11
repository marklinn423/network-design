# Hotel and Casino Network Design

Sanitized Cisco configs and design notes from a two-site hotel and casino network I built in a lab (BAIST Network Management capstone): an Edmonton main site with a FortiGate HA pair and redundant Catalyst cores, plus a Calgary disaster-recovery site over IPsec.

![Network diagram](images/network-diagram.jpg)

## Design at a glance

| Area | Design |
|---|---|
| Segmentation | 9 VRFs (VRF-lite), one per security zone: servers/management, IT, staff, voice, printers, POS (PCI), gaming, visitors, BYOD |
| Inter-zone traffic | Never routed on the core. Each VRF has a /29 transit link from *each* core to the FortiGate, grouped into one firewall zone, so every zone-to-zone flow hits policy and either core can fail |
| Routing | A separate OSPFv2 and OSPFv3 process per VRF, area 0; passive by default, so adjacencies form only on firewall transit links. DR site in area 1 over IPsec |
| Gateway redundancy | HSRPv2 on two Catalyst 9300 cores (IPv4 and IPv6), active roles split between the cores |
| Firewall | FortiGate 70F active-passive HA with session pickup; SD-WAN over two ISPs with SLA health checks; UTM (AV, web/DNS filter, IPS, app control) on all internet traffic; Geo-IP blocking |
| DR site | Route-based IKEv2 IPsec to Calgary, OSPF area 1 over the tunnel; only specific flows allowed (read-only DC replication, Veeam to the DR repository, monitoring) |
| Wireless | Corporate SSIDs bridged to their VLANs, WPA2-Enterprise via NPS; guest SSIDs isolated with traffic shaping (platinum guests prioritized) |
| Layer 2 | Rapid-PVST with root bridges split to match HSRP; LACP port-channels; every access switch dual-homed to both cores |
| IPv6 | Dual-stack on every user VLAN, a /64 per VLAN, DHCPv6 relay, OSPFv3 |
| Access security | Unused native VLAN, unused ports shut in a black-hole VLAN with port-security, BPDU guard on edge ports, root guard on downlinks |
| Isolation ACLs | Visitor networks denied all private address space; server and management VLANs accept only the specific flows they need |
| Management | AAA via Windows NPS (RADIUS) with local fallback, SSH only with VTY ACLs, SNMPv3 and syslog to LibreNMS, configs backed up by Oxidized |

## Files

| File | What it shows |
|---|---|
| [`cisco/core-switch.cfg`](cisco/core-switch.cfg) | Core switch: VRFs, SVIs with HSRP, per-VRF OSPF/OSPFv3, transit links, ACLs, AAA |
| [`cisco/access-switch.cfg`](cisco/access-switch.cfg) | Access switch: dual-homed LACP uplinks, edge-port hardening, AP trunks |
| [`fortigate/firewall.conf`](fortigate/firewall.conf) | FortiGate: transit interfaces and zones, HA, SD-WAN, OSPF/OSPFv3, IPsec to DR, Wi-Fi SSIDs, firewall and shaping policies |
| [`docs/vlan-plan.md`](docs/vlan-plan.md) | VLAN, subnet, VRF and HSRP table, transit links, and zone summary |

Each config has comment blocks (`! ==` on Cisco, `#` on FortiGate) explaining the reasoning behind each section.

## Why VRFs and a firewall instead of ACLs on the core?

With plain inter-VLAN routing, the core switch can route between every VLAN, and security depends on a growing pile of ACLs. Here the core *can't* route between zones at all: each VRF is its own routing table, and its only way out is the firewall. Adding a new zone means adding a VRF, a transit link and firewall policy, and the existing zones aren't affected. PCI systems (POS) and gaming machines stay in small, isolated scopes, which is what an auditor wants to see.

## What I learned

Splitting each security zone into its own VRF, with its own OSPF process and transit link to the firewall, taught me that good segmentation comes from the design, not from piling ACLs onto the core. A strict numbering scheme (VLAN, route distinguisher and OSPF process all matching) was what kept nine VRFs readable.

Preparing these configs for publishing taught me something too. Reading them line by line to strip out secrets, I found things I'd missed while building: a leftover local admin account with a plain-text password, admin access still enabled on a WAN interface, and an SD-WAN gateway outside its interface's subnet. That's now a habit: review a config as if someone else wrote it before calling it done.

---
Sanitized: passwords, hashes, keys, certificates, serial numbers, local accounts, lab-only policies and the domain are removed. IPv4 addresses are mapped to 10.0.&lt;vlan&gt;.0 and IPv6 to the 2001:DB8::/32 documentation prefix.
