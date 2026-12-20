# Practical 02 – Default Routing

> Source file: `2_Default_Routing.pkt` (Packet Tracer 9.0.1.0858)
> **Heads-up:** the saved state contains several addressing/cabling mismatches (listed in *Result*). The commands below show the configuration **as saved**, and a corrected plan is given separately.

## A. Practical Number and Title

**Practical 02 – Default Routing** – two routers, each with a LAN, joined by a /30 link and using default routes (`0.0.0.0/0`).

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Names |
|---|---|---|---|
| 2 | Router | 2911 | Router0, Router1 |
| 2 | Switch | 2960-24TT | Switch0, Switch1 |
| 4 | PC | PC-PT | PC0 – PC3 |

**Cabling**
- Copper **crossover**: Router0 Gi0/1 ↔ Router1 Gi0/1
- Copper **straight-through**: Router0 Gi0/0 ↔ Switch0 Fa0/1; Router1 Gi0/0 ↔ Switch1 Fa0/1; Switch0 Fa0/2 ↔ PC0; Switch0 Fa0/3 ↔ PC1; Switch1 Fa0/2 ↔ PC2; Switch1 Fa0/3 ↔ PC3
- All links saved as `functional = true`

## Configuration Steps & Commands (Per Device)

> Switch0 and Switch1 are at default configuration (no commands saved).

### PCs (as saved)

| PC | IP | Mask | Gateway |
|---|---|---|---|
| PC0 | 198.162.1.2 | 255.255.255.0 | 198.162.1.1 |
| PC1 | 192.168.1.6 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.4 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.5 | 255.255.255.0 | 192.168.2.1 |

> PC0 uses **198.162.1.x** (not 192.168.1.x) – looks like a typo `[Verify in Packet Tracer]`.

### Router0 (as saved)
Steps: address Gi0/0 (LAN side) and Gi0/1 (link to Router1), then add a default route.
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 172.16.1.8
end
write memory
```

### Router1 (as saved)
```
enable
configure terminal
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
ip route 0.0.0.0 0.0.0.0 172.16.1.8
ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
write memory
```

### Corrected plan (consistent with the cabling; `[Verify in Packet Tracer]`)
The cabling puts the router-to-router link on **Gi0/1 of both routers** and the LANs on **Gi0/0**. A consistent version of the same addressing would be:
```
! Router0
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.0.0.2

! Router1
interface GigabitEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```
PC0 would then need `192.168.1.x` (e.g. a free host address in 192.168.1.0/24) with gateway 192.168.1.1.

### Verification commands (used in the file's command history)
```
show ip interface brief     ! Router1
show ip route               ! Router1
```
Recommended: `ping`, `show ip route` on both routers, `tracert` from PC1 to PC2 → `[Verify in Packet Tracer]`.

## C. Result

Conclusions drawn **only from the saved configuration** (no ping or routing-table output is stored in the file):

| # | Observation | Effect |
|---|---|---|
| 1 | Router1's IPs are swapped relative to the cabling: Gi0/0 (to Switch1/PCs) = 10.0.0.2/30, Gi0/1 (to Router0) = 192.168.2.1/24 | PC2/PC3 (gateway 192.168.2.1) are on the segment that has 10.0.0.2; Router0 (10.0.0.1/30) and Router1's 10.0.0.2 are **not on the same link** |
| 2 | Router0 Gi0/0 = 192.168.1.2 but PC1's gateway is 192.168.1.1 | PC1 has no gateway answering |
| 3 | PC0 is in 198.162.1.0/24 | Different network from Router0's LAN |
| 4 | Router0's only default route points to 172.16.1.8, a network no interface is on | Next hop unreachable, route would not be usable |
| 5 | Router1 holds two defaults (172.16.1.8 and 10.0.0.1) | The 172.16.1.8 one is stale |

So in its saved state this lab is **not expected to give end-to-end connectivity** between 192.168.1.0/24 and 192.168.2.0/24 `[Verify in Packet Tracer]`. The command history shows several rounds of re-addressing (192.168.1.x, 172.16.x.x, 10.0.0.x) before the final state, which explains the leftovers.

## D. Conclusion

This practical is about **default routes** (`ip route 0.0.0.0 0.0.0.0 <next-hop>`): a stub router with a single exit needs only one "gateway of last resort" instead of a route per remote network. The saved file also illustrates the key checks when a default route does not work: the next hop must be on a directly connected subnet, interface IPs must match the physical cabling, host gateways must equal the router interface address, and stale routes should be removed (`no ip route ...`).
