# Practical 05 – Inter-VLAN Routing Without a Trunk (One Router Port per VLAN)

> Source file: `5_Routing_Without_Trunk.pkt` (Packet Tracer 9.0.1.0858)

## A. Practical Number and Title

**Practical 05 – Routing Without Trunk** – inter-VLAN routing using **two separate router interfaces**, each connected to its own access port in its own VLAN (no 802.1Q trunk, no sub-interfaces).

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 1 | Router | 2911 | Router0 |
| 1 | Switch | 2960-24TT | Switch0 |
| 4 | PC | PC-PT | PC0 – PC3 |

**Cabling (all copper straight-through; saved as `functional = true`)**
- PC0 → Switch0 Fa0/1, PC1 → Fa0/2, PC2 → Fa0/3, PC3 → Fa0/4
- Switch0 Fa0/5 ↔ Router0 Gi0/0
- Router0 Gi0/1 ↔ Switch0 Fa0/6

**VLAN / addressing plan**

| VLAN | Name | Switch ports | Subnet | Router interface (gateway) | Hosts |
|---|---|---|---|---|---|
| 10 | HR | Fa0/1, Fa0/2, **Fa0/5** | 192.168.10.0/24 | Gi0/0 – 192.168.10.1 | PC0 .2, PC1 .3 |
| 20 | IT | Fa0/3, Fa0/4, **Fa0/6** | 192.168.20.0/24 | Gi0/1 – 192.168.20.1 | PC2 .2, PC3 .3 |

## Configuration Steps & Commands (Per Device)

### PCs (Desktop → IP Configuration → Static)

| PC | IP | Mask | Gateway |
|---|---|---|---|
| PC0 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.3 | 255.255.255.0 | 192.168.20.1 |

### Switch0
Steps: create VLANs 10 (HR) and 20 (IT) → put the PC ports **and one router-facing port per VLAN** into access mode in the right VLAN.
```
enable
configure terminal
vlan 10
 name HR
exit
vlan 20
 name IT
exit
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
exit
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
exit
interface fa0/5
 switchport mode access
 switchport access vlan 10
exit
interface fa0/6
 switchport mode access
 switchport access vlan 20
exit
end
write
```

### Router0
Steps: one IP address on each physical interface – each acts as the gateway of one VLAN.
```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
end
```
> The history ends after the Gi0/1 configuration with no `write memory` on the router; the interface settings are present in the saved running-config.

### Verification commands
None in the saved history. Recommended (`[Verify in Packet Tracer]`):
```
show vlan brief             ! Switch0
show ip interface brief     ! Router0 (Gi0/0 and Gi0/1 up/up)
show ip route               ! Router0 (two connected networks)
ping 192.168.20.2           ! from PC0
```

## C. Result

From the saved configuration:
- VLAN names (HR, IT) and all six access-port assignments are present; there is **no trunk** on the switch.
- Router0 Gi0/0 and Gi0/1 carry the correct gateway addresses for VLAN 10 and VLAN 20, and the PCs' gateways match.
- Link state of all cables is saved as up.

Ping results are **not stored** → `[Verify in Packet Tracer]`. Expected: same-VLAN traffic stays on the switch; VLAN 10 ↔ VLAN 20 traffic goes out one switch port into the router and back in through the other, because the router's two connected networks route between them.

## D. Conclusion

This lab shows that inter-VLAN routing does not strictly need a trunk: dedicating **one router interface per VLAN** works, with the router's directly connected routes doing the inter-VLAN forwarding. The trade-off versus router-on-a-stick (Practical 03) is that it uses one physical router port and one switch port per VLAN, so it does not scale beyond a few VLANs; the trunk/sub-interface method does.
