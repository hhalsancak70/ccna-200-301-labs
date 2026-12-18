# Lab 04 — IPv4 Addressing, Equal-Size Subnetting and Client Checks

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.6_·_1.7_·_1.10-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

One /24 block, split by hand into eight equal subnets and handed out to three LANs and a loopback on a single router. The lab then looks at the client side: what a wrong subnet mask does, what a PC gives itself when no DHCP server answers, and how to read the addressing on a host.

![Topology](topology.svg)

## Objectives

- Split 172.16.40.0/24 into 8 equal subnets and write out each one's ID, mask, host range and broadcast.
- Address a router's LAN interfaces and a /32 loopback, and the hosts behind them, from a set of placement rules.
- Read `show ip interface brief` and the connected (C) and local (L) routes.
- See what a wrong mask on a host does to ARP and reachability.
- Recognise RFC 1918 private ranges, APIPA (169.254.0.0/16) and loopback (127.0.0.0/8).

## Files

| File | What it is |
| --- | --- |
| [`ipv4-subnetting.pkt`](ipv4-subnetting.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`configs/SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) · [`SW3.cfg`](configs/SW3.cfg) | Commented commands to rebuild each device |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Subnetting 172.16.40.0/24

Eight equal subnets need 3 borrowed bits (2³ = 8), so the prefix grows from /24 to **/27**.

- Mask: **255.255.255.224**. Block size: 256 − 224 = **32**.
- Hosts per subnet: 2⁵ − 2 = **30**.
- Each broadcast is one below the next subnet ID.

I numbered the subnets **1 to 8**, so subnet 1 is the one that starts at .0.

| # | Subnet ID | Mask | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- | --- |
| 1 | 172.16.40.0 | /27 · 255.255.255.224 | 172.16.40.1 | 172.16.40.30 | 172.16.40.31 |
| 2 | 172.16.40.32 | /27 · 255.255.255.224 | 172.16.40.33 | 172.16.40.62 | 172.16.40.63 |
| 3 | 172.16.40.64 | /27 · 255.255.255.224 | 172.16.40.65 | 172.16.40.94 | 172.16.40.95 |
| 4 | 172.16.40.96 | /27 · 255.255.255.224 | 172.16.40.97 | 172.16.40.126 | 172.16.40.127 |
| 5 | 172.16.40.128 | /27 · 255.255.255.224 | 172.16.40.129 | 172.16.40.158 | 172.16.40.159 |
| 6 | 172.16.40.160 | /27 · 255.255.255.224 | 172.16.40.161 | 172.16.40.190 | 172.16.40.191 |
| 7 | 172.16.40.192 | /27 · 255.255.255.224 | 172.16.40.193 | 172.16.40.222 | 172.16.40.223 |
| 8 | 172.16.40.224 | /27 · 255.255.255.224 | 172.16.40.225 | 172.16.40.254 | 172.16.40.255 |

## Devices and addressing

Placement rules: R1 takes the **first** usable address of each LAN, the PC the **last**. Loopback0 is the last usable address of subnet 7, as a /32.

| LAN | Subnet | R1 interface | PC | PC gateway |
| --- | --- | --- | --- | --- |
| LAN-A | 1 · 172.16.40.0/27 | Gi0/0 · 172.16.40.1 | PC1 · 172.16.40.30 | 172.16.40.1 |
| LAN-B | 3 · 172.16.40.64/27 | Gi0/1 · 172.16.40.65 | PC2 · 172.16.40.94 | 172.16.40.65 |
| LAN-C | 6 · 172.16.40.160/27 | Gi0/2 · 172.16.40.161 | PC3 · 172.16.40.190 | 172.16.40.161 |
| — | 7 · 172.16.40.192/27 | Loopback0 · 172.16.40.222/32 | — | — |

| Device | Model | Notes |
| --- | --- | --- |
| R1 | Cisco 2911 | Gi0/0 → SW1, Gi0/1 → SW2, Gi0/2 → SW3 |
| SW1 · SW2 · SW3 | Catalyst 2960-24TT | Gi0/1 to R1, Fa0/1 to the PC. No IP address needed |
| PC1 · PC2 · PC3 | PC-PT | MACs 0002.4aab.4dbd · 00d0.badb.c146 · 000a.4107.8ed7 |

All cables are copper straight-through. Subnets 2, 4, 5 and 8 stay free for later growth.

## Configuration

```cisco
interface GigabitEthernet0/0
 description ## TO-SW1 ##
 ip address 172.16.40.1 255.255.255.224
 no shutdown
interface GigabitEthernet0/1
 description ## TO-SW2 ##
 ip address 172.16.40.65 255.255.255.224
 no shutdown
interface GigabitEthernet0/2
 description ## TO-SW3 ##
 ip address 172.16.40.161 255.255.255.224
 no shutdown
interface Loopback0
 ip address 172.16.40.222 255.255.255.255
```

No routing protocol is needed: every subnet is directly connected to R1, so R1 already knows all of them.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | Every PC | `ping` the other two PCs and 172.16.40.222 | ✔ |
| 2 | R1 | `show ip interface brief` | Three Gi ports and Loopback0 up/up with the addresses above |
| 3 | R1 | `show ip route connected` | One C line per LAN and one for the loopback |
| 4 | PC1 | `ipconfig /all` | 172.16.40.30 · 255.255.255.224 · gateway 172.16.40.1 |

### Results

**R1.** All four interfaces are up/up. The connected routes are the three /27 LANs and the /32 loopback:

![R1 show ip interface brief and connected routes](images/r1-interfaces-connected-routes.png)

The task asked how many lines each LAN gets and what **L** means. On real IOS 15, `show ip route` lists **two lines per LAN**:

```
C    172.16.40.0/27 is directly connected, GigabitEthernet0/0
L    172.16.40.1/32 is directly connected, GigabitEthernet0/0
```

- **C (connected)** is the whole subnet: "this network is out of this interface".
- **L (local)** is a /32 for the router's *own* address on that interface. Packets for that one address are for the router itself, not to be forwarded.

Packet Tracer's `show ip route connected` prints only the C lines, which is why the screenshot has four lines and no L. Loopback0 gets just one line on real IOS too: its address is already a /32, so the C entry and the local entry are the same thing.

**PC1 `ipconfig /all`.** Address, mask and gateway match the plan. DHCP Servers and DNS Servers are 0.0.0.0 because the PC is set statically. The IPv6 link-local `FE80::202:4AFF:FEAB:4DBD` is built from the MAC 0002.4AAB.4DBD (EUI-64), even though no IPv6 is configured.

![PC1 ipconfig /all](images/pc1-ipconfig-all.png)

## Experiments

### A wrong mask on PC3

PC3 keeps 172.16.40.190 and gateway .161, but its mask goes from /27 to **/24**. A host uses its mask for one decision only: is the destination on my own link (ARP for it directly) or not (send it to the gateway)?

| Ping | What PC3 decides | What happens |
| --- | --- | --- |
| PC3 → R1 Gi0/2 (.161) | .161 is on my link, under both masks | ✔ Normal |
| PC3 → PC1 (.30) | With /24, .30 looks local, so PC3 **ARPs for 172.16.40.30 directly** instead of using the gateway | PC1 is on a different segment and never sees that ARP. The ping still works because R1 has **proxy ARP** on by default: R1 knows a route to .30 through Gi0/0, so it answers the ARP with its own Gi0/2 MAC. PC3's frame then reaches R1, which routes it. Turn proxy ARP off on Gi0/2 (`no ip proxy-arp`) and this ping fails |
| PC1 → PC3 | PC1's mask is correct, so it sends to its gateway | The echo reaches PC3. For the reply, PC3 ARPs for .30 directly again and depends on proxy ARP the same way |

In Simulation mode the giveaway is PC3's ARP request: it asks "who has 172.16.40.30?" instead of "who has 172.16.40.161?". A wrong mask often goes unnoticed because proxy ARP hides it, and it breaks as soon as proxy ARP is off or the far address really is on another router's network. PC3's mask was set back to /27 afterwards.

### No DHCP server

Setting PC2 to DHCP in a network with no DHCP server leaves it with an address from **169.254.0.0/16**, called **APIPA** (Automatic Private IP Addressing) or IPv4 link-local. The PC picks it itself after its DHCP Discovers go unanswered. It has no gateway, so it can only talk to other APIPA hosts on the same link. In practice a 169.254.x.x address on a client means "DHCP failed". PC2 went back to its static address afterwards.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| R1 Gi0/1's description said `TO-SW1` (found during review) | Copy-paste from Gi0/0 | `description ## TO-SW2 ##` |
| No L routes in `show ip route connected` | Packet Tracer omits them with that filter | Expected; see the explanation above |

## What I learned

- **Subnetting in three steps:** borrowed bits from the number of subnets (8 → 3 bits → /27), block size from the mask (256 − 224 = 32), then count up in blocks. The broadcast is always the next subnet ID minus one.
- **Count your subnets carefully.** Whether "subnet 1" means the first block (.0) or the second (.32) changes every address in the plan. I numbered them 1–8. Many guides, and some exam questions, number them from 0, so the counting has to be agreed before the addressing starts.
- **The router owns two routes per interface:** C for the network, L for its own /32. Neither needs a routing protocol.
- **A host's mask decides ARP vs gateway.** A mask that is too short makes remote hosts look local. Proxy ARP can hide the mistake, so a working ping does not prove the mask is right.
- **Special ranges:** RFC 1918 private ranges are 10.0.0.0/8, 172.16.0.0/12 (172.16.0.0–172.31.255.255) and 192.168.0.0/16. 169.254.0.0/16 is APIPA and 127.0.0.0/8 is loopback. 100.64.0.0/10 is shared address space for carrier-grade NAT, not RFC 1918.
- **On a Mac,** `ifconfig en0` shows the address and mask, `netstat -rn` the default gateway, and `scutil --dns` the DNS servers. A home LAN address is RFC 1918 private; the router translates it to a public address with NAT.

### Exam-style questions

1. *Broadcast address of 172.16.40.100/27?* → **172.16.40.127.** /27 means blocks of 32. 100 falls in the block 96–127, and the broadcast is the last address of that block.
2. *Which two are RFC 1918 private addresses?* → **172.31.200.5** and **10.255.0.1.** 172.15.x is just outside 172.16.0.0/12, 192.169.x is not 192.168, and 100.64.0.1 is CGNAT shared space.
3. *A PC gets no DHCP answer and gives itself 169.254.18.7. Which is true?* → **It is an APIPA address and can only talk to other APIPA devices on the same link.**
4. *Which is a valid host in 192.168.10.64/26?* → **192.168.10.100.** /26 means blocks of 64, so this subnet runs .64–.127. .64 is the subnet ID, .127 the broadcast, and .130 belongs to the next subnet.

## Next steps

- A Simulation-mode screenshot of PC3's ARP with the /24 mask, before and after `no ip proxy-arp` on R1 Gi0/2.
