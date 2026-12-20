# Practical 06 – DHCP with VLANs (Router as DHCP Server over a Trunk)

> Source file: `6_DHCP_With_LAN.pkt` (Packet Tracer 8.2.2.0400)

## A. Practical Number and Title

**Practical 06 – DHCP With LAN** – a Cisco router serves DHCP to two VLANs (HR and IT) through an 802.1Q trunk and sub-interfaces, plus a pool for the untagged LAN on the main interface.

## B. Requirements

**Software**
- Cisco Packet Tracer 8.2.2.0400

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 1 | Router (DHCP server + inter-VLAN gateway) | ISR4331 | Router0 |
| 1 | Switch | 2960-24TT | Switch0 |
| 4 | PC (DHCP clients) | PC-PT | PC0 – PC3 |

**Cabling (copper straight-through; all saved as `functional = true`)**
- PC0 → Switch0 Fa0/1, PC1 → Fa0/2, PC2 → Fa0/3, PC3 → Fa0/4
- Router0 Gi0/0/0 ↔ Switch0 Fa0/5 (trunk)

**Addressing plan**

| Network | VLAN | Ports | Gateway | DHCP pool | Clients |
|---|---|---|---|---|---|
| 192.168.10.0/24 | 10 (HR) | Fa0/1–2 | Gi0/0/0.10 – .1 | VLAN10_POOL | PC0, PC1 |
| 192.168.20.0/24 | 20 (IT) | Fa0/3–4 | Gi0/0/0.20 – .1 | VLAN20_POOL | PC2, PC3 |
| 192.168.1.0/24 | untagged / native | – | Gi0/0/0 – .1 | LAN_POOL | none connected |

## Configuration Steps & Commands (Per Device)

### PC0 – PC3
Desktop → IP Configuration → select **DHCP** (saved as DHCP enabled on all four PCs).

### Switch0
Steps: create VLANs → access ports → trunk toward the router.
```
enable
configure terminal
vlan 10
 name HR
exit
vlan 20
 name IT
exit
interface range fastEthernet 0/1-2
 switchport mode access
 switchport access vlan 10
exit
interface range fastEthernet 0/3-4
 switchport mode access
 switchport access vlan 20
exit
interface fastEthernet 0/5
 switchport mode trunk
exit
end
```

### Router0
Steps: bring up Gi0/0/0 with the LAN address → create sub-interfaces → exclude gateways from the pools → define the three pools.
```
enable
configure terminal
interface gigabitEthernet 0/0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet 0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.1.1
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
ip dhcp pool LAN_POOL
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
exit
ip dhcp pool VLAN10_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
exit
ip dhcp pool VLAN20_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit
end
```
No `dns-server` is configured in any pool.

### Verification commands
None in the saved history after the DHCP configuration. Recommended (`[Verify in Packet Tracer]`):
```
show ip dhcp binding         ! Router0
show ip dhcp pool            ! Router0
show vlan brief              ! Switch0
show interfaces trunk        ! Switch0
ipconfig /all                ! on each PC
ping 192.168.20.x            ! PC0 → a VLAN 20 host (use the leased address)
```

## C. Result

From the saved file:
- All four PCs are saved with DHCP enabled and with a recorded DHCP-server address: **PC0 and PC1 → 192.168.10.1**, **PC2 and PC3 → 192.168.20.1**. This indicates each PC received a DHCP response from the pool matching its VLAN.
- The default gateway stored for each PC matches its VLAN (192.168.10.1 / 192.168.20.1).
- The actual leased host addresses are **not stored** (the IP fields are empty in the saved state) → `[Verify in Packet Tracer]`. Ping results are likewise not stored.
- LAN_POOL (192.168.1.0/24) is configured but no PC is in that network, so it has no clients here.

Note: the command history starts with unrelated NAT/addressing experiments on this router (e.g. `ip nat inside source static ...`, 192.168.2.x, 200.1.1.x). None of that remains in the final running configuration.

## D. Conclusion

The lab combines **DHCP on a Cisco router** with **VLANs and router-on-a-stick**: one DHCP pool per VLAN, each pool tied to the sub-interface subnet, so clients in different VLANs receive addresses and gateways from the right scope. Key points: exclude the gateway address with `ip dhcp excluded-address`, give each pool a `network` and `default-router`, use `dot1Q` sub-interfaces so the router sees each VLAN's DHCP broadcasts, and trunk the switch port facing the router. Adding `dns-server` to the pools would be the natural next step.
