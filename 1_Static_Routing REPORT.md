# Practical 01 – Static Routing (file contains an OSPF dynamic-routing lab)

> Source file: `1_Static_Routing.pkt` (Packet Tracer 9.0.1.0858)
> **Important finding:** despite the file name, the saved configuration has **no `ip route` (static) statements**. All six routers run **OSPF process 1, area 0**. This report documents what is actually in the file. If your lab sheet required static routes, see the note at the end of *Configuration Steps*.

## A. Practical Number and Title

**Practical 01 – Static Routing** (as named in the file) – implemented as a six-router, four-LAN topology with OSPF (single area) providing end-to-end routing.

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware (all from the file)**

| Qty | Device | Model | Names in file |
|---|---|---|---|
| 6 | Router | ISR4331 | Router0 – Router5 |
| 4 | Switch | 2960-24TT | Switch0 – Switch3 |
| 8 | PC | PC-PT | PC0 – PC7 |

**Cabling (from the link table)**
- Copper **crossover**: router-to-router links (5 links)
- Copper **straight-through**: router-to-switch and switch-to-PC links (11 links)
- All 16 links are saved as `functional = true`

**Topology (as cabled)**

| Link | Subnet | Endpoint A | Endpoint B |
|---|---|---|---|
| Router0 – Router4 | 100.1.1.0/30 | Router0 Gi0/0/0 – 100.1.1.1 | Router4 Gi0/0/0 – 100.1.1.2 |
| Router2 – Router4 | 101.1.1.0/30 | Router2 Gi0/0/0 – 101.1.1.1 | Router4 Gi0/0/1 – 101.1.1.2 |
| Router4 – Router5 | 200.1.1.0/30 | Router4 Gi0/0/2 – 200.1.1.1 | Router5 Gi0/0/2 – 200.1.1.2 |
| Router1 – Router5 | 100.1.2.0/30 | Router1 Gi0/0/0 – 100.1.2.1 | Router5 Gi0/0/0 – 100.1.2.2 |
| Router3 – Router5 | 101.1.2.0/30 | Router3 Gi0/0/0 – 101.1.2.1 | Router5 Gi0/0/1 – 101.1.2.2 |

| LAN | Router interface (gateway) | Switch | Hosts |
|---|---|---|---|
| 192.168.30.0/24 | Router0 Gi0/0/1 – .1 | Switch0 (Fa0/1 uplink) | PC0 .10, PC1 .11 |
| 192.168.40.0/24 | Router1 Gi0/0/1 – .1 | Switch1 | PC2 .10, PC3 .11 |
| 192.168.10.0/24 | Router2 Gi0/0/1 – .1 | Switch2 | PC4 .10, PC5 .11 |
| 192.168.20.0/24 | Router3 Gi0/0/1 – .1 | Switch3 | PC6 .10, PC7 .11 |

All PCs use mask 255.255.255.0 and the Gi0/0/1 address of their router as default gateway. No DNS is set.

## Configuration Steps & Commands (Per Device)

> The switches (Switch0–Switch3) are at default configuration (all ports in VLAN 1, no commands entered). PCs are configured statically (Desktop → IP Configuration).

### PCs (Desktop → IP Configuration → Static)

| PC | IP | Mask | Gateway |
|---|---|---|---|
| PC0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC1 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |
| PC2 | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |
| PC3 | 192.168.40.11 | 255.255.255.0 | 192.168.40.1 |
| PC4 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC5 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC6 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC7 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

### Router0 (LAN 192.168.30.0/24)
1. Address the WAN and LAN interfaces and bring them up.
2. Enable OSPF for both connected networks.

```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 100.1.1.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
router ospf 1
 network 100.1.1.0 0.0.0.3 area 0
 network 192.168.30.0 0.0.0.255 area 0
end
write memory
```

### Router1 (LAN 192.168.40.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 100.1.2.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 192.168.40.1 255.255.255.0
 no shutdown
router ospf 1
 network 100.1.2.0 0.0.0.3 area 0
 network 192.168.40.0 0.0.0.255 area 0
end
write memory
```

### Router2 (LAN 192.168.10.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 101.1.1.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
router ospf 1
 network 101.1.1.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
end
write memory
```

### Router3 (LAN 192.168.20.0/24)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 101.1.2.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
router ospf 1
 network 101.1.2.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 0
end
write memory
```

### Router4 (core, left)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 100.1.1.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 101.1.1.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 200.1.1.1 255.255.255.252
 no shutdown
router ospf 1
 network 100.1.1.0 0.0.0.3 area 0
 network 101.1.1.0 0.0.0.3 area 0
 network 200.1.1.0 0.0.0.3 area 0
end
write memory
```

### Router5 (core, right)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 100.1.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/1
 ip address 101.1.2.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/0/2
 ip address 200.1.1.2 255.255.255.252
 no shutdown
router ospf 1
 network 100.1.2.0 0.0.0.3 area 0
 network 101.1.2.0 0.0.0.3 area 0
 network 200.1.1.0 0.0.0.3 area 0
end
write memory
```

### Verification commands (used in the file's command history)
```
show ip interface brief      ! Router2, Router0
show ip ospf neighbor        ! Router4
show ip route                ! Router0 (last command typed)
```
Recommended additional checks (outputs were **not saved** in the file → `[Verify in Packet Tracer]`):
```
show ip route ospf
ping 192.168.20.10           ! from PC0, repeat for each LAN pair
tracert 192.168.20.10
```

### If the lab sheet requires *static* routes
The file does not contain them, so none are listed here (`[Verify in Packet Tracer]` against your lab sheet). The pattern would be `ip route <remote-network> <mask> <next-hop>` on each router, with next hops taken from the /30 links in the topology table above.

## C. Result

What the file proves:
- Every router-to-router /30 pair is addressed consistently (e.g. 100.1.1.1 ↔ 100.1.1.2) and matches the cabling.
- Each router advertises all of its connected networks in OSPF area 0, so the design is complete for full reachability between the four LANs.
- All cables are saved in the "functional" (link-up) state.
- Command history shows `show ip ospf neighbor` was run on Router4 and `show ip route` on Router0, but **their outputs are not stored**.

What cannot be confirmed from the file:
- OSPF neighbour states, routing tables, and ping/traceroute results → `[Verify in Packet Tracer]`.
- Mistyped commands in the history (e.g. `neywork`, `netwoerk`, `eouter`) were rejected and retyped; they do not appear in the final configuration.

## D. Conclusion

This lab demonstrates a multi-router topology with point-to-point /30 links, router-on-the-LAN gateways, and **OSPF single-area dynamic routing** that learns all LAN prefixes automatically. Key takeaways: (1) wildcard masks in OSPF `network` statements (0.0.0.3 for /30, 0.0.0.255 for /24); (2) every connected subnet must be advertised for end-to-end reachability; (3) dynamic routing removes the need to enter a route per remote network, in contrast to static routing. The file name suggests static routing was intended, so confirm which method your submission needs.
