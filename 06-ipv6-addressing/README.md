# Lab 06 — IPv6 Address Types: GUA, Link-Local, ULA, EUI-64 and Multicast

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.8_·_1.9_·_3.3-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

An IPv6 interface has several addresses at once, and each one has its own job. This lab puts every address type on a small two-router network: global unicast, unique local, link-local, EUI-64 and the multicast groups that come with them. Two static routes join the LANs, one with a global next hop and one with a link-local next hop.

![Topology](topology.svg)

## Objectives

- Work out a modified EUI-64 address from a MAC address on paper, then check it on the router.
- Configure a global and a unique local address on the same interface.
- Address hosts with SLAAC and statically, with a link-local default gateway.
- Write a static route with a global next hop and a default route with a link-local next hop.
- Read the multicast groups an interface joins, and the IPv6 neighbor table.

## Files

| File | What it is |
| --- | --- |
| [`ipv6-addressing.pkt`](ipv6-addressing.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`R2.cfg`](configs/R2.cfg) · [`SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each device |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Address types

| Type | Range | In this lab |
| --- | --- | --- |
| Global unicast (GUA) | 2000::/3 | 2001:db8:6:x::/64. Routed on the Internet (2001:db8::/32 itself is reserved for documentation) |
| Unique local (ULA) | FC00::/7, in practice FD | fd06:6:6:1::/64 on LAN1. Private, like RFC 1918 |
| Link-local | FE80::/10 | On every IPv6 interface. Never forwarded by a router |
| Multicast | FF00::/8 | FF02::1, FF02::2 and solicited-node groups |

## Devices and addressing

| Device | Interface | Address | Link-local |
| --- | --- | --- | --- |
| R1 | Gi0/0 | 2001:db8:6:1::1/64 and fd06:6:6:1::1/64 | FE80::1 |
| R1 | Gi0/1 | 2001:db8:6:12::/64 EUI-64 → 2001:db8:6:12:204:9aff:fe22:1a02 | automatic, FE80::204:9AFF:FE22:1A02 |
| R2 | Gi0/0 | 2001:db8:6:12::2/64 | FE80::2 |
| R2 | Gi0/1 | 2001:db8:6:2::1/64 | FE80::2 |
| PC1 | Fa0 | SLAAC → fd06:6:6:1:20a:f3ff:fec1:7bad | automatic, gateway FE80::1 |
| PC2 | Fa0 | 2001:db8:6:1::20/64, static | automatic, gateway FE80::1 |
| PC3 | Fa0 | SLAAC → 2001:db8:6:2:2e0:b0ff:fe1c:723a | automatic, gateway FE80::2 |

| From | To | Cable |
| --- | --- | --- |
| R1 Gi0/1 | R2 Gi0/0 | Crossover |
| R1 Gi0/0 | SW1 Gi0/1 | Straight-through |
| R2 Gi0/1 | SW2 Gi0/1 | Straight-through |
| SW1 Fa0/1 · Fa0/2 | PC1 · PC2 | Straight-through |
| SW2 Fa0/1 | PC3 | Straight-through |

The routers are Cisco 2911s and the switches Catalyst 2960-24TTs. FE80::2 is on both of R2's interfaces, which is fine: a link-local address only has to be unique on its own link.

## EUI-64 by hand

R1 Gi0/1 has the MAC address `0004.9A22.1A02`.

| Step | Result |
| --- | --- |
| Split the MAC in half | `0004.9A` · `22.1A02` |
| Put `FFFE` in the middle | `0004:9AFF:FE22:1A02` |
| Flip the 7th bit of the first byte (`00` → `02`) | `0204:9AFF:FE22:1A02` |
| Add the prefix | **2001:DB8:6:12:204:9AFF:FE22:1A02** |

The router agrees, and its automatic link-local address ends in the same interface ID:

![R1 show ipv6 interface brief](images/r1-eui64.png)

## Configuration

```cisco
! R1
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:6:1::1/64
 ipv6 address FD06:6:6:1::1/64
interface GigabitEthernet0/1
 ipv6 address 2001:DB8:6:12::/64 eui-64
ipv6 route 2001:DB8:6:2::/64 2001:DB8:6:12::2

! R2
ipv6 unicast-routing
interface GigabitEthernet0/0
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:6:12::2/64
interface GigabitEthernet0/1
 ipv6 address FE80::2 link-local
 ipv6 address 2001:DB8:6:2::1/64
ipv6 route ::/0 GigabitEthernet0/0 FE80::204:9AFF:FE22:1A02
```

R1's route uses R2's **global** address, so the next hop alone is enough. R2's default route uses R1's **link-local** address, so it also needs the exit interface: the same FE80 address could exist on every link, and the router can't tell which one is meant.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show ipv6 interface brief` | The EUI-64 address on Gi0/1 matches the one worked out by hand |
| 2 | R1 | `show ipv6 interface gi0/0` | GUA, ULA and three multicast groups |
| 3 | R2 | `show ipv6 route` | `S ::/0` via R1's link-local address and Gi0/0 |
| 4 | PC1 and PC2 | `ping` PC3 | ✔ 4/4 from both |
| 5 | PC1 | `tracert` PC3 | fd06:6:6:1::1 → 2001:db8:6:12::2 → PC3 |
| 6 | R1 | `show ipv6 neighbors` | PC1, PC2 and R2 |

### Results

**R2's routing table.** The default route shows both parts, the link-local next hop and the exit interface:

![R2 show ipv6 route](images/r2-routes.png)

**PC1.** The ping to PC3 works, with TTL 126 = 128 − 2 routers:

![PC1 ipconfig and ping to PC3](images/pc1-ipconfig-ping.png)

### Where PC1's address came from

- **Prefix:** from R1's Router Advertisement.
- **Interface ID:** PC1 made it from its own MAC `000A.F3C1.7BAD` with EUI-64, giving `20A:F3FF:FEC1:7BAD`.
- **Gateway:** R1's link-local address, the source of the advertisement.

R1 has two prefixes on this LAN, and PC1 did take the ULA. A real host forms one address **per advertised prefix**, so it would hold a GUA and a ULA together. Packet Tracer's PC shows only one. R1's neighbor table still had `2001:DB8:6:1:20A:F3FF:FEC1:7BAD` for the same MAC, so PC1 had used the global prefix earlier.

PC1 still reaches PC3 from its ULA because both routers are mine and R2's default route covers the way back. On the Internet a ULA source would not be routed.

### The multicast groups on R1 Gi0/0

![R1 show ipv6 interface gi0/0](images/r1-multicast-groups.png)

| Group | Who is in it |
| --- | --- |
| FF02::1 | All nodes on the link. This takes the place of the IPv4 broadcast |
| FF02::2 | All routers on the link. R1 joined it because of `ipv6 unicast-routing` |
| FF02::1:FF00:1 | Solicited-node group, built from the last 24 bits of a unicast address |

The interface has three unicast addresses (FE80::1, 2001:db8:6:1::1 and fd06:6:6:1::1) but only **one** solicited-node group. All three end in `00:0001`, so they share it.

### The neighbor table

`show ipv6 neighbors` is the IPv6 counterpart of the **ARP table**: IPv6 address, MAC address and interface. R1 knew PC1 and PC2 on Gi0/0 and R2 on Gi0/1. PC1 and R2 were listed several times, once per address, with the same MAC each time. NDP fills this table with Neighbor Solicitations to the solicited-node group, not with broadcasts.

### Shortening addresses

| Full | Short |
| --- | --- |
| 2001:0db8:0000:0006:0000:0000:0000:0001 | **2001:db8:0:6::1** |
| fd06:0000:0006:0001:0000:0000:0ab0:0001 | **fd06:0:6:1::ab0:1** |

`::` can appear only once and goes to the longest run of zero blocks. Only *leading* zeros are dropped, so `0ab0` becomes `ab0`, not `ab`.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `eui-64` on R1 Gi0/1 gave `2001:DB8:6:12::1` instead of the address from the MAC | The interface also had `ipv6 address FE80::1 link-local`. Packet Tracer then takes the interface ID from the **link-local address**. Tested both ways: without it the address is `...:204:9AFF:FE22:1A02`, and adding FE80::1 turns it back into `::1` | Left the link-local address on Gi0/1 automatic, and pointed R2's default route at it |
| R1 Gi0/1 had an extra address, `2001:DB8:6:12::` | The prefix had also been entered without `eui-64`. An all-zero interface ID is the subnet-router anycast address, not a normal host address | `no ipv6 address 2001:DB8:6:12::/64` |

## What I learned

- **EUI-64 is three steps:** split the MAC, insert `FFFE`, flip the 7th bit. Flipping turns a first byte of `00` into `02`, which is why these addresses so often start with `2`.
- **Check a generated address against the MAC.** The wrong `::1` address worked perfectly, so a ping would never have shown the problem.
- **A link-local next hop needs an exit interface,** because the address alone doesn't say which link.
- **SLAAC needs a router that advertises.** The prefix and the gateway come from the Router Advertisement, and the host adds the rest.
- **Solicited-node groups are shared** by addresses with the same last 24 bits.

### Exam-style questions

1. *An interface with MAC 0050.56AB.1234 uses EUI-64 with 2001:db8:1:1::/64. Which address does it get?* → **2001:db8:1:1:0250:56FF:FEAB:1234.** `FFFE` goes in the middle and `00` becomes `02`.
2. *Which address type is never forwarded to another link by a router?* → **Link-local.**
3. *What is the solicited-node multicast address of 2001:db8:6:1::1?* → **FF02::1:FF00:1.** FF02::1:FF plus the last 24 bits, `00:0001`.
4. *What is required when an IPv6 default route uses a link-local next hop?* → **The exit interface has to be given as well.**

## Next steps

- Simulation mode: follow the Neighbor Solicitation to the solicited-node group and compare it with an ARP broadcast.
- Compare the EUI-64 behaviour with a manual link-local address on real IOS.
