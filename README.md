# CCNA 200-301 Labs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/exam-CCNA_200--301_v1.1-005073)
![Labs](https://img.shields.io/badge/labs-11%2F48-2ea44f)

A 48-day series of **exam-style Cisco Packet Tracer labs** that walks through the whole CCNA 200-301 blueprint in order: one topic lab per day, two timed exam simulations, and a two-day final that builds a realistic enterprise network. Every lab is built from an empty topology, with no starting configs.

Earlier, freer-form labs live in [packet-tracer-labs](https://github.com/hhalsancak70/packet-tracer-labs).

Every lab folder has the same layout:

- a working **`.pkt` file**,
- a **topology diagram** and the **addressing / cabling** tables,
- **device configs**: a commented rebuild script (`.cfg`) and the exported `show running-config` (`.txt`),
- **verification** commands with the results and screenshots,
- **troubleshooting notes** and **what I learned**, including answers to the lab's exam-style questions.

## Labs

| # | Lab | Topics | Exam topics |
| --- | --- | --- | --- |
| 01 | [CLI Basics and Secure Device Access](01-cli-device-access/) | Console access from a laptop, `enable secret` vs `enable password`, console/VTY passwords, type 7 encryption, minimum password length, MOTD banner, switch management SVI + default gateway, running vs startup config, `show version` / `show flash` | 2.8 · 5.3 · 5.4 |
| 02 | [How a Switch Decides: MAC Table, Flooding and a Hub](02-mac-table-flooding/) | MAC learning from the source address, flooding of broadcasts and unknown unicast, filtering, a hub's repeat-everything behaviour, several MACs per port, static MAC entries, collision vs broadcast domains | 1.1 · 1.13 · 2.1 |
| 03 | [Interface and Cable Problems: Duplex, Speed, Status Codes](03-interface-cable-issues/) | Straight-through vs crossover and auto-MDIX, interface states (admin down, down/down, up/down, err-disabled), speed and duplex mismatch, CDP duplex-mismatch message, late collisions vs CRC/runts, reading `show interfaces`, port descriptions, shutting unused ports, copper vs multimode vs single-mode fiber | 1.3 · 1.4 |
| 04 | [IPv4 Addressing, Equal-Size Subnetting and Client Checks](04-ipv4-subnetting/) | Splitting a /24 into 8 × /27 (subnet ID, host range, broadcast), addressing from placement rules, a /32 loopback, connected (C) vs local (L) routes, a wrong host mask and proxy ARP, APIPA, RFC 1918 ranges, reading host addressing on Windows/macOS/Linux | 1.6 · 1.7 · 1.10 |
| 05 | [VLSM: One Block, Subnets of Different Sizes](05-vlsm/) | One /22 cut into /23, /25, /26, /27 and three /30s (largest first, no gaps), three routers with serial WAN links and DCE clocking, static routes to the branch LANs, default routes to HQ, reading a traceroute from the routing tables, one summary route | 1.6 · 3.3 |
| 06 | [IPv6 Address Types: GUA, Link-Local, ULA, EUI-64 and Multicast](06-ipv6-addressing/) | Modified EUI-64 worked out by hand and checked against the MAC, a GUA and a ULA on one interface, SLAAC and static hosts with a link-local gateway, static route via a global next hop, default route via link-local + exit interface, solicited-node and other multicast groups, neighbor table vs ARP, shortening addresses | 1.8 · 1.9 · 3.3 |
| 07 | [VLANs, Access Ports and a Voice VLAN](07-vlans-access-ports/) | Named VLANs on two switches, access ports, one cable per VLAN between the switches (no trunk yet), a phone and a PC on one port with data + voice VLAN, unused ports parked in a shut-down VLAN, management SVI that stays down without a port in its VLAN, deleted VLAN → inactive ports, `vlan.dat` vs startup-config | 2.1 |
| 08 | [802.1Q Trunks, the Native VLAN and DTP](08-trunking-dtp/) | One trunk instead of a cable per VLAN, DTP mode combinations (auto/desirable/trunk/access/nonegotiate), static trunks without DTP, native VLAN moved off VLAN 1, allowed VLAN list and `add`, management VLAN across three switches, CDP native VLAN mismatch, reading the three sections of `show interfaces trunk` | 2.1 · 2.2 |
| 09 | [Inter-VLAN Routing 1: Router-on-a-Stick and the Legacy Method](09-intervlan-roas-legacy/) | 802.1Q subinterfaces with a native VLAN subinterface, static trunk to a router, legacy routing with one router port per VLAN, joining two sites with summary static routes (and a summary that misses one subnet), switch default gateway, wrong encapsulation and shut parent interface, legacy vs ROAS vs L3 switch | 2.1 · 2.2 · 3.3 |
| 10 | [Inter-VLAN Routing 2: Layer 3 Switch, SVIs and a Routed Port](10-intervlan-l3-switch/) | `ip routing` on a 3560, one SVI per VLAN, a routed port with `no switchport`, dot1q encapsulation on a switch that also does ISL, default route out and one /16 summary back, switch default gateway, when an SVI is up/up, L3 switch vs router-on-a-stick | 1.1 · 2.1 · 3.3 |
| 11 | [CDP and LLDP Neighbor Discovery](11-cdp-lldp/) | Mapping a topology from `show cdp neighbors [detail]` and `show lldp neighbors`, CDP vs LLDP defaults and capability codes, turning both off per port and globally, LLDP transmit/receive per port, holdtime expiry | 2.3 |

## Plan

| Week | Labs | Focus (CCNA domain) |
| --- | --- | --- |
| 1 | 01–07 | Device access, switching basics, cabling, IPv4 subnetting and VLSM, IPv6 addressing, VLANs (1.0 · 2.0) |
| 2 | 08–14 | Trunking/DTP, inter-VLAN routing, CDP/LLDP, EtherChannel, STP (2.0) |
| 3 | 15–21 | Rapid PVST+, STP protection, the routing table, IPv4/IPv6 static routes, OSPF (2.0 · 3.0) |
| 4 | 22–28 | OSPF tuning, HSRP, DHCPv4, DNS/DHCPv6, NAT/PAT, NTP/Syslog (3.0 · 4.0) |
| 5 | 29–35 | SNMP/TFTP, SSH, QoS, standard/extended/IPv6 ACLs, port security (4.0 · 5.0) |
| 6 | 36–42 | DHCP snooping/DAI, AAA, wireless (SOHO, WLC, WPA2-Enterprise), GRE/IPsec, hardening (2.0 · 5.0) |
| 7 | 43–48 | Controllers/SDN, REST/JSON, Ansible and AI in network operations, two timed exam simulations, **final enterprise network** (6.0 · all) |

## How to use a lab

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account).
2. Open the lab folder and read its `README.md`.
3. Open the `.pkt` to explore the finished lab, or rebuild it from an empty topology with the scripts in `configs/`.

## License

[MIT](LICENSE)
