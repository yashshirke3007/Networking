# Practical 04 – Static and Default Routing (Hub-and-Spoke over Serial Links)

> Source file: `4_Static_Default_Routing.pkt` (Packet Tracer 9.0.1.0858)

## A. Practical Number and Title

**Practical 04 – Static and Default Routing** – a central router (Router4) with **static routes** to four remote LANs, and four spoke routers (Router0–Router3) each using a **default route** back to the hub.

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Names |
|---|---|---|---|
| 5 | Router | 2911 (with serial WAN interface cards) | Router0 – Router4 |
| 5 | Switch | 2960-24TT | Switch0 – Switch4 |
| 10 | PC | PC-PT | PC0 – PC9 |

Router4 shows 8 serial interfaces (Serial0/0/0, 0/0/1, 0/1/0, 0/1/1, 0/2/0, 0/2/1, 0/3/0, 0/3/1); each spoke shows Serial0/3/0 and 0/3/1. The exact module names installed are `[Verify in Packet Tracer]`.

**Cabling**
- **Serial** cables (4): hub to each spoke (see table). Which end is DCE is `[Verify in Packet Tracer]` (the saved config lists `clock rate 2000000` on serial ports at both ends, so it does not identify DCE).
- **Straight-through** copper: each router Gi0/0 → its switch Fa0/3; each PC → switch Fa0/1 or Fa0/2.
- All links saved as `functional = true`.

**Topology**

| WAN link (/30) | Spoke side | Hub (Router4) side |
|---|---|---|
| 100.0.0.0/30 | Router0 Se0/3/0 – 100.0.0.1 | Se0/3/0 – 100.0.0.2 |
| 100.0.0.4/30 | Router1 Se0/3/0 – 100.0.0.5 | Se0/2/0 – 100.0.0.6 |
| 100.0.0.8/30 | Router2 Se0/3/0 – 100.0.0.9 | Se0/3/1 – 100.0.0.10 |
| 100.0.0.12/30 | Router3 Se0/3/0 – 100.0.0.13 | Se0/2/1 – 100.0.0.14 |

| LAN | Router Gi0/0 (gateway) | Switch | Hosts |
|---|---|---|---|
| 192.168.10.0/24 | Router0 – .1 | Switch0 | PC0 .2, PC1 .3 |
| 192.168.20.0/24 | Router1 – .1 | Switch1 | PC2 .2, PC3 .3 |
| 192.168.30.0/24 | Router2 – .1 | Switch2 | PC4 .2, PC5 .3 |
| 192.168.40.0/24 | Router3 – .1 | Switch3 | PC6 .2, PC7 .3 |
| 192.168.50.0/24 | Router4 – .1 | Switch4 | PC8 .2, PC9 .3 |

## Configuration Steps & Commands (Per Device)

> All switches are at default configuration. PCs are static: IP `192.168.X.2` / `.3`, mask 255.255.255.0, gateway `192.168.X.1` for LAN X = 10, 20, 30, 40, 50 as in the table above.

### Router0 (spoke, LAN 192.168.10.0/24)
Steps: address LAN and serial interfaces → default route to hub.
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Serial0/3/0
 ip address 100.0.0.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 100.0.0.2
end
write memory
```

### Router1 (spoke, LAN 192.168.20.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface Serial0/3/0
 ip address 100.0.0.5 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 100.0.0.6
end
write memory
```

### Router2 (spoke, LAN 192.168.30.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface Serial0/3/0
 ip address 100.0.0.9 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 100.0.0.10
end
write memory
```

### Router3 (spoke, LAN 192.168.40.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.40.1 255.255.255.0
 no shutdown
interface Serial0/3/0
 ip address 100.0.0.13 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 100.0.0.14
end
write memory
```

### Router4 (hub, LAN 192.168.50.0/24)
Steps: address LAN + four serial links → one **static route per spoke LAN**, pointing to that spoke's serial address.
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
interface Serial0/3/0
 ip address 100.0.0.2 255.255.255.252
 clock rate 2000000
 no shutdown
interface Serial0/2/0
 ip address 100.0.0.6 255.255.255.252
 clock rate 2000000
 no shutdown
interface Serial0/3/1
 ip address 100.0.0.10 255.255.255.252
 clock rate 2000000
 no shutdown
interface Serial0/2/1
 ip address 100.0.0.14 255.255.255.252
 clock rate 2000000
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 100.0.0.1
ip route 192.168.20.0 255.255.255.0 100.0.0.5
ip route 192.168.30.0 255.255.255.0 100.0.0.9
ip route 192.168.40.0 255.255.255.0 100.0.0.13
end
write memory
```
> `clock rate` is only accepted on the DCE end of a serial cable; apply it where Packet Tracer shows the clock icon `[Verify in Packet Tracer]`.

### Verification commands
No `show`/`ping` commands are present in the saved history for this lab. Recommended (`[Verify in Packet Tracer]`):
```
show ip interface brief      ! all routers
show ip route                ! Router4: 4 static (S) routes; spokes: S* 0.0.0.0/0
ping 192.168.40.2            ! from PC0 (spoke to spoke via hub)
ping 192.168.50.2            ! from PC0 (spoke to hub LAN)
```

## C. Result

From the saved configuration:
- All four WAN /30 pairs match on both ends and match the cabling.
- Router4 has exactly one static route per spoke LAN, each with the correct next hop; every spoke has a single default route to Router4's address on its link.
- Each PC's gateway equals its router's Gi0/0 address.
- All links are saved as up.

Ping/route-table results are **not stored** in the file → `[Verify in Packet Tracer]`. By design, any spoke-to-spoke traffic is expected to travel spoke → hub (default route) → other spoke (static route). The history shows a mistyped command on Router3 (`ip route 100.0.0.14 255.255.255.252`) that was replaced by the correct default route.

## D. Conclusion

The practical contrasts the two non-dynamic routing methods: **static routes** on the hub (precise, one per remote network, needs maintenance as the network grows) and **default routes** on stub spokes (one rule covers everything not directly connected). It also covers serial WAN addressing with /30 subnets and DCE clocking. Hub-and-spoke with a default route on each spoke is the simplest possible scalable design when all inter-site traffic passes through one central router.
