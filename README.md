# Networking
# Cisco Packet Tracer Practicals – Report Index

Reports generated from nine `.pkt` files (Packet Tracer 9.0.1.0858 and 8.2.2.0400). Each folder has a `REPORT.md` and a copy of its source `.pkt`.

| # | Practical | Topic | Report | Source file |
|---|---|---|---|---|
| 01 | Static Routing (file actually uses OSPF) | 6 routers, 4 LANs, OSPF area 0 | [REPORT](practical-01-static-routing/REPORT.md) | `1_Static_Routing.pkt` |
| 02 | Default Routing | 2 routers, default routes | [REPORT](practical-02-default-routing/REPORT.md) | `2_Default_Routing.pkt` |
| 03 | Inter-VLAN Routing | Router-on-a-stick, 3 VLANs | [REPORT](practical-03-inter-vlan-routing/REPORT.md) | `3_Inter_VLAN.pkt` |
| 04 | Static and Default Routing | Hub-and-spoke over serial links | [REPORT](practical-04-static-and-default-routing/REPORT.md) | `4_Static_Default_Routing.pkt` |
| 05 | Routing Without Trunk | One router port per VLAN | [REPORT](practical-05-routing-without-trunk/REPORT.md) | `5_Routing_Without_Trunk.pkt` |
| 06 | DHCP With LAN | Router DHCP over VLANs + trunk | [REPORT](practical-06-dhcp-with-lan/REPORT.md) | `6_DHCP_With_LAN.pkt` |
| 07 | DHCP Without VLAN | Router DHCP, single LAN | [REPORT](practical-07-dhcp-without-vlan/REPORT.md) | `7_DHCP_Winout_VLAN.pkt` |
| 08 | Static NAT | One-to-one NAT | [REPORT](practical-08-static-nat/REPORT.md) | `8_Static_NAT.pkt` |
| 09 | PAT NAT | NAT overload | [REPORT](practical-09-pat-nat/REPORT.md) | `9_Pat_NAT.pkt` |

## How these reports were produced

- The `.pkt` files were decoded to read each device's saved **running-config**, PC IP settings, cabling, and the **command history** stored in the file.
- Configuration commands come from the saved running-config (cleaned of typos from the history).
- Ping results, routing tables, DHCP bindings and NAT tables are **not saved inside `.pkt` files**, so *Result* sections state only what the saved configuration supports. Anything needing a live check is marked `[Verify in Packet Tracer]`.

## Things to check before submitting

1. **Practical 01** is named "Static Routing" but contains OSPF and no static routes.
2. **Practical 02** has addressing/cabling mismatches in the saved state (Router1 IPs swapped relative to cables, PC0 on 198.162.1.x, stale 172.16.1.8 default route). See its Result section and corrected plan.
3. **Practicals 06–08** carry leftover history from earlier experiments; the reports use only the final saved configuration.
4. **Practical 04**: confirm which serial end is DCE.
