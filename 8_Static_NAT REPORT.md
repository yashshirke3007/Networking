# Practical 08 – Static NAT

> Source file: `8_Static_NAT.pkt` (Packet Tracer 9.0.1.0858)

## A. Practical Number and Title

**Practical 08 – Static NAT** – a router maps a private server address (192.168.20.10) to a fixed public-style address (203.0.113.10) so it can be reached from the "outside" network.

## B. Requirements

**Software**
- Cisco Packet Tracer 9.0.1.0858

**Hardware**

| Qty | Device | Model | Name |
|---|---|---|---|
| 1 | Router (NAT) | ISR4331 | Router0 |
| 2 | Switch | 2960-24TT | Switch0 (outside side), Switch1 (inside side) |
| 1 | PC (outside client) | PC-PT | PC0 |
| 1 | Server (inside) | Server-PT | Server0 |

**Cabling (copper straight-through; all saved as `functional = true`)**
- PC0 → Switch0 Fa0/1; Switch0 Fa0/2 ↔ Router0 Gi0/0/0
- Router0 Gi0/0/1 ↔ Switch1 Fa0/2; Server0 → Switch1 Fa0/1

**Addressing**

| Device | Interface | Address | NAT role |
|---|---|---|---|
| Router0 | Gi0/0/0 | 192.168.10.1/24 | `ip nat outside` |
| Router0 | Gi0/0/1 | 192.168.20.1/24 | `ip nat inside` |
| PC0 | Fa0 | 192.168.10.11/24, GW 192.168.10.1 | outside host |
| Server0 | Fa0 | 192.168.20.10/24, GW 192.168.20.1 | inside host |
| Static NAT | | 192.168.20.10 ↔ **203.0.113.10** | |

## Configuration Steps & Commands (Per Device)

### PC0 and Server0 (Desktop → IP Configuration → Static)
Use the values in the addressing table (no DNS set).

### Switch0 / Switch1
Default configuration – no commands saved.

### Router0
Steps: address both interfaces → mark inside and outside → add the one-to-one static translation.
```
enable
configure terminal
interface GigabitEthernet0/0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat outside
 no shutdown
exit
interface GigabitEthernet0/0/1
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
 no shutdown
exit
ip nat inside source static 192.168.20.10 203.0.113.10
end
write memory
```

### Verification commands
None for this final topology are in the saved command history. Recommended (`[Verify in Packet Tracer]`):
```
show ip nat translations     ! Router0
show ip nat statistics       ! Router0
ping 203.0.113.10            ! from PC0
ping 192.168.20.10           ! from PC0 – compare with the line above
```

## C. Result

From the saved file:
- Interface addresses, inside/outside roles and the single static mapping `192.168.20.10 → 203.0.113.10` are present in the running configuration, and the PC/Server addresses and gateways match the router interfaces.
- All links are saved as up.
- No ping, `show ip nat translations` or `show ip nat statistics` output is stored, so **translation hits are not evidenced** → `[Verify in Packet Tracer]`.

Caveat on the command history: it only contains commands from an **earlier, different topology** that was reused in this file (several routers, 10.0.0.x links and static routes). The NAT configuration itself does not appear in that history, so the commands above come from the saved running-config.

## D. Conclusion

Static NAT creates a permanent **one-to-one** mapping between an inside local address and an inside global address, which lets an inside server be reached from outside using a fixed public address. Key points: label interfaces with `ip nat inside` / `ip nat outside`, then define the mapping with `ip nat inside source static <local> <global>`; verify with `show ip nat translations`. Unlike PAT (Practical 09), each mapped host consumes one public address.
