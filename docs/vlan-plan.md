# VLAN and VRF plan

Generated from the sanitized core switch config. Addresses are example ranges:
the third octet of each IPv4 subnet matches the VLAN ID, and each VLAN has an
IPv6 /64 under 2001:DB8:2000::/48.

## User and server VLANs

| VLAN | Name | VRF | IPv4 subnet | Gateway (HSRP VIP) | IPv6 subnet | HSRP active |
|---|---|---|---|---|---|---|
| 25 | Printers | VRF_PRINT | 10.0.25.0/24 | 10.0.25.1 | 2001:db8:2000:25::/64 | CSW-02 |
| 26 | Phones | VRF_VOICE | 10.0.26.0/25 | 10.0.26.1 | 2001:db8:2000:26::/64 | CSW-01 |
| 30 | Endpoints-Common | VRF_STAFF | 10.0.30.0/24 | 10.0.30.1 | 2001:db8:2000:30::/64 | CSW-02 |
| 32 | Endpoints-Hotel | VRF_STAFF | 10.0.32.0/22 | 10.0.32.1 | 2001:db8:2000:32::/64 | CSW-01 |
| 36 | Endpoints-Casino | VRF_STAFF | 10.0.36.0/22 | 10.0.36.1 | 2001:db8:2000:36::/64 | CSW-02 |
| 40 | Wifi-CS-Corp | VRF_STAFF | 10.0.40.0/23 | 10.0.40.1 | 2001:db8:2000:40::/64 | CSW-01 |
| 44 | Wifi-HT-Corp | VRF_STAFF | 10.0.44.0/23 | 10.0.44.1 | 2001:db8:2000:44::/64 | CSW-02 |
| 48 | Wifi-Com-Corp | VRF_STAFF | 10.0.48.0/24 | 10.0.48.1 | 2001:db8:2000:48::/64 | CSW-01 |
| 50 | Servers | VRF_SVRMGMT | 10.0.50.0/25 | 10.0.50.1 | 2001:db8:2000:50::/64 | CSW-01 |
| 52 | Mgmt | VRF_SVRMGMT | 10.0.52.0/24 | 10.0.52.1 | 2001:db8:2000:52::/64 | CSW-02 |
| 54 | IT | VRF_ADMIN | 10.0.54.0/24 | 10.0.54.1 | 2001:db8:2000:54::/64 | CSW-02 |
| 60 | TV | VRF_VISITOR | 172.20.60.0/23 | 172.20.60.1 | 2001:db8:2000:60::/64 | CSW-01 |
| 62 | HT-Guestroom | VRF_VISITOR | 172.20.62.0/24 | 172.20.62.1 | 2001:db8:2000:62::/64 | CSW-02 |
| 80 | POS | VRF_PCI | 10.0.80.0/24 | 10.0.80.1 | 2001:db8:2000:80::/64 | CSW-02 |
| 88 | CSGaming | VRF_GAMING | 10.0.88.0/21 | 10.0.88.1 | 2001:db8:2000:88::/64 | CSW-01 |

Not routed on the core: **105** Security doors, **112/100** cameras and camera management (separate surveillance switches), **666** unused native VLAN, **777** black-hole VLAN for unused ports.

## Firewall transit links (one per VRF)

| VLAN | VRF | Transit /29 | OSPF process |
|---|---|---|---|
| 989 | VRF_ADMIN | 10.0.89.0/29 | 89 |
| 990 | VRF_BYOD | 10.0.90.0/29 | 90 |
| 992 | VRF_VOICE | 10.0.92.0/29 | 92 |
| 993 | VRF_PRINT | 10.0.93.0/29 | 93 |
| 994 | VRF_SVRMGMT | 10.0.94.0/29 | 94 |
| 996 | VRF_STAFF | 10.0.96.0/29 | 96 |
| 997 | VRF_PCI | 10.0.97.0/29 | 97 |
| 999 | VRF_VISITOR | 10.0.99.0/29 | 99 |

## Zone summary

| VRF | What lives there | Notes from the config |
|---|---|---|
| VRF_SVRMGMT | Servers (50), device management (52) | Inbound ACL allows only specific flows (IT VLAN, Hyper-V nodes, RADIUS, monitoring, backups over SSH) |
| VRF_ADMIN | IT staff (54) | Static route to the camera management network |
| VRF_STAFF | Hotel, casino and common staff, corporate Wi-Fi | Largest zone: six VLANs share one VRF and one transit link |
| VRF_VOICE | IP phones (26) | DHCP comes from the firewall, not the domain controllers |
| VRF_PRINT | Printers (25) | Own VRF, so printers can't reach management |
| VRF_PCI | Point of sale (80) | Separate VRF keeps payment systems in a small PCI scope |
| VRF_GAMING | Gaming machines (88) | No transit link and no OSPF: not routed off the core |
| VRF_VISITOR | TV (60), guest rooms (62) | ACL denies every RFC1918 destination: internet only |
| VRF_BYOD | Staff personal devices (200) | No SVI on the core, only the transit link |

All traffic between VRFs goes through the FortiGate, where firewall policy decides what's allowed.
