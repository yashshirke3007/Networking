# Practical 07 – DHCP Without VLAN (Single LAN)

> Source file: `7_DHCP_Winout_VLAN.pkt` (Packet Tracer 8.2.2.0400)

## A. Practical Number and Title

**Practical 07 – DHCP Without VLAN** – a Cisco router acts as DHCP server for one flat LAN (192.168.1.0/24); no VLANs or trunks.

## B. Requirements

**Software**
- Cisco Packet Tracer 8.2.2.0400

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 1 | Router (DHCP server) | ISR4331 | Router0 |
| 1 | Switch | 2960-24TT | Switch0 |
| 4 | PC (DHCP clients) | PC-PT | PC0 – PC3 |

**Cabling (copper straight-through; all saved as `functional = true`)**
- PC0 → Switch0 Fa0/1, PC1 → Fa0/2, PC2 → Fa0/3, PC3 → Fa0/4
- Router0 Gi0/0/0 ↔ Switch0 Fa0/5

**Addressing**

| Item | Value |
|---|---|
| Network | 192.168.1.0/24 |
| Router/gateway | Router0 Gi0/0/0 – 192.168.1.1 |
| Pool | LAN_POOL |
| Excluded | 192.168.1.1 |

## Configuration Steps & Commands (Per Device)

### PC0 – PC3
Desktop → IP Configuration → **DHCP** (saved as DHCP enabled on all four).

### Switch0
Default configuration – no commands saved (all ports in VLAN 1).

### Router0
Steps: address Gi0/0/0 → exclude the router's own address → create the pool with network and default gateway.
```
enable
configure terminal
interface gigabitEthernet 0/0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 192.168.1.1
ip dhcp pool LAN_POOL
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
end
```

### Verification commands
None in the saved history after DHCP was configured. Recommended (`[Verify in Packet Tracer]`):
```
show ip dhcp binding        ! Router0
show ip dhcp pool           ! Router0
ipconfig /all               ! each PC
ping 192.168.1.1            ! from each PC
```

## C. Result

From the saved file:
- All four PCs are saved with DHCP enabled, DHCP-server address **192.168.1.1**, and default gateway **192.168.1.1**. This indicates they received a response from LAN_POOL.
- The leased host addresses are **not stored** (IP fields empty in the saved state) and no ping output is saved → `[Verify in Packet Tracer]`.
- The history begins with unrelated earlier experiments (NAT statements, 192.168.2.x, 200.1.1.x addressing) that are not in the final running configuration. A mistyped `ip dncp excluded-address` was rejected and retyped.

## D. Conclusion

This is the baseline DHCP lab: a router provides **automatic IP addressing, mask and default gateway** to every host in a single broadcast domain. Key commands are `ip dhcp excluded-address` (protect static addresses such as the gateway) and `ip dhcp pool` with `network` and `default-router`. It is the starting point for Practical 06, which extends the same idea to multiple VLANs.
