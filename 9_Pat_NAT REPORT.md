# Practical 09 – PAT (NAT Overload)

> Source file: `9_Pat_NAT.pkt` (Packet Tracer 9.0.1.0858)

## A. Practical Number and Title

**Practical 09 – PAT NAT** – Port Address Translation (NAT overload): many private hosts share the single address on Router1's outside interface (200.1.1.1) to reach a server beyond Router0.

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 2 | Router | ISR4331 | Router1 (NAT router), Router0 (outside router) |
| 1 | Switch | 2960-24TT | Switch0 |
| 3 | PC | PC-PT | PC0 – PC2 |
| 1 | Server | Server-PT | Server0 |

**Cabling (all saved as `functional = true`)**
- Copper **crossover**: Router1 Gi0/0/0 ↔ Router0 Gi0/0/0; Router0 Gi0/0/1 ↔ Server0 Fa0
- Copper **straight-through**: PC0 → Switch0 Fa0/1, PC1 → Fa0/2, PC2 → Fa0/3; Router1 Gi0/0/1 ↔ Switch0 Fa0/4

**Addressing**

| Device | Interface | Address | Role |
|---|---|---|---|
| Router1 | Gi0/0/1 | 192.168.10.1/24 | `ip nat inside` |
| Router1 | Gi0/0/0 | 200.1.1.1/24 | `ip nat outside` |
| Router0 | Gi0/0/0 | 200.1.1.2/24 | link to Router1 |
| Router0 | Gi0/0/1 | 10.10.10.1/24 | LAN of Server0 |
| PC0 / PC1 / PC2 | Fa0 | 192.168.10.10 / .20 / .30 (/24, GW 192.168.10.1) | inside hosts |
| Server0 | Fa0 | 10.10.10.10/24, GW 10.10.10.1 | outside server |

## Configuration Steps & Commands (Per Device)

### PCs and Server0 (Desktop → IP Configuration → Static)
Use the values in the addressing table (no DNS set).

### Switch0
Default configuration – no commands saved.

### Router1 (NAT router)
Steps: address and label interfaces → default route toward Router0 → ACL selecting the inside subnet → overload NAT on the outside interface.
```
enable
configure terminal
interface GigabitEthernet0/0/1
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 200.1.1.1 255.255.255.0
 ip nat outside
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 200.1.1.2
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/0/0 overload
end
```

### Router0 (outside router – no NAT, no routing protocol)
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 200.1.1.2 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/0/1
 ip address 10.10.10.1 255.255.255.0
 no shutdown
exit
end
```
Router0 has no route to 192.168.10.0/24, which is fine for PAT: replies are addressed to 200.1.1.1, a directly connected network.

### Verification commands
None in the saved history. Recommended (`[Verify in Packet Tracer]`):
```
show ip nat translations     ! Router1 (several entries, same inside global 200.1.1.1, different ports)
show ip nat statistics       ! Router1
ping 10.10.10.10             ! from PC0, PC1, PC2
```

## C. Result

From the saved file:
- The PAT rule (`access-list 1` + `ip nat inside source list 1 interface Gi0/0/0 overload`), inside/outside labels, default route and all interface addresses are present and consistent with the cabling.
- All three PCs have the right gateway; Server0's gateway is Router0's Gi0/0/1.
- All cables are saved as up.
- **No translation table, ping, or NAT statistics output is stored**, so successful translation is not evidenced → `[Verify in Packet Tracer]`. Expected if working: PC0–PC2 can reach 10.10.10.10, and Router1 shows one inside-global address (200.1.1.1) with different port numbers per PC.

The history shows a first attempt at addressing Router0 Gi0/0/1 as 8.8.8.1/24, later changed to 10.10.10.1/24; only the final value is in the running config. A mistyped `no sutdown` was retyped.

## D. Conclusion

PAT (NAT overload) lets many private hosts share **one public address**, with the router distinguishing sessions by source port. Required pieces: inside/outside interface roles, an ACL defining which inside addresses may be translated, a default route to the outside, and the `overload` keyword on `ip nat inside source list ... interface ...`. Compared with static NAT (Practical 08), PAT conserves public addresses but does not provide a fixed inbound mapping to any single host.
