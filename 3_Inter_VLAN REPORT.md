# Practical 03 – Inter-VLAN Routing (Router-on-a-Stick)

> Source file: `3_Inter_VLAN.pkt` (Packet Tracer 9.0.1.0858)

## A. Practical Number and Title

**Practical 03 – Inter-VLAN Routing** – three VLANs on one switch, routed by a single router interface with 802.1Q sub-interfaces (router-on-a-stick).

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 1 | Router | 1941 | Router0 |
| 1 | Switch | 2960-24TT | Switch0 |
| 6 | PC | PC-PT | PC0 – PC5 |

**Cabling**
- Copper **straight-through**: PC0–PC5 to Switch0 Fa0/1 – Fa0/6 (in order); Router0 Gi0/0 ↔ Switch0 Gi0/1 (trunk link)
- All links saved as `functional = true`

**VLAN / addressing plan (from the file)**

| VLAN | Name | Switch ports | Subnet | Gateway (sub-interface) | Hosts |
|---|---|---|---|---|---|
| 10 | computer | Fa0/1 – Fa0/2 | 192.168.10.0/24 | Gi0/0.10 – 192.168.10.1 | PC0 .10, PC1 .11 |
| 20 | cybersecurity | Fa0/3 – Fa0/4 | 192.168.20.0/24 | Gi0/0.20 – 192.168.20.1 | PC2 .10, PC3 .11 |
| 30 | AIML | Fa0/5 – Fa0/6 | 192.168.30.0/24 | Gi0/0.30 – 192.168.30.1 | PC4 .10, PC5 .11 |

Trunk: Switch0 Gi0/1 (`switchport mode trunk`) ↔ Router0 Gi0/0.

## Configuration Steps & Commands (Per Device)

### PCs (Desktop → IP Configuration → Static)

| PC | IP | Mask | Gateway |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC5 | 192.168.30.11 | 255.255.255.0 | 192.168.30.1 |

### Switch0
Steps: create VLANs and names → assign access ports → make Gi0/1 a trunk → save.
```
enable
configure terminal
vlan 10
 name computer
vlan 20
 name cybersecurity
vlan 30
 name AIML
exit
interface range fastEthernet 0/1-2
 switchport mode access
 switchport access vlan 10
exit
interface range fastEthernet 0/3-4
 switchport mode access
 switchport access vlan 20
exit
interface range fastEthernet 0/5-6
 switchport mode access
 switchport access vlan 30
exit
interface gigabitEthernet 0/1
 switchport mode trunk
end
write memory
```

### Router0
Steps: bring up the physical interface (no IP), then create one dot1Q sub-interface per VLAN.
```
enable
configure terminal
interface gigabitEthernet 0/0
 no shutdown
exit
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
write memory
```

### Verification commands
None were run in the saved command history. Recommended (`[Verify in Packet Tracer]`):
```
show vlan brief              ! Switch0
show interfaces trunk        ! Switch0
show ip interface brief      ! Router0
show ip route                ! Router0 (expect three connected /24s)
ping 192.168.20.10           ! from PC0 (inter-VLAN)
ping 192.168.10.11           ! from PC0 (same VLAN)
```

## C. Result

Established from the saved configuration:
- Port-to-VLAN assignments, VLAN names and the trunk on Gi0/1 are present in the final switch config.
- The three sub-interfaces use the correct dot1Q tags and gateway addresses, and each PC's gateway matches its VLAN's sub-interface.
- Physical link state is up for all cables.

Not stored in the file (so **not claimed**): ping results, `show vlan brief`/`show ip route` output → `[Verify in Packet Tracer]`. Expected behaviour if everything is up: same-VLAN pings work through the switch; inter-VLAN pings work only via Router0.

Minor note: one mistyped command (`switcport`) was rejected and retyped correctly.

## D. Conclusion

The lab shows **VLAN segmentation** (separate broadcast domains per department) and **inter-VLAN routing with router-on-a-stick**: one trunk carries tagged frames, and the router's dot1Q sub-interfaces act as the default gateway for each VLAN. Key points: `switchport mode access` + `switchport access vlan` for hosts, `switchport mode trunk` toward the router, and `encapsulation dot1Q <vlan-id>` on each sub-interface before assigning its IP.
