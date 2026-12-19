# Lab 05 — VLSM: One Block, Subnets of Different Sizes

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.6_·_3.3-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Real LANs are not all the same size. This lab takes one /22 block, cuts it into seven subnets that each fit their own host count, spreads them over a headquarters and two branches, and joins the sites with static and default routes.

![Topology](topology.svg)

## Objectives

- Choose the smallest prefix that fits each network, from 300 hosts down to 2.
- Lay the subnets out from largest to smallest with no gaps and no overlaps.
- Address three routers and four hosts from a set of placement rules, with the serial clock on the DCE side.
- Reach the branch LANs with one static route each, and send everything else from the branches to R-HQ with a default route.
- Explain the path a traceroute takes from the routing tables.

## Files

| File | What it is |
| --- | --- |
| [`vlsm.pkt`](vlsm.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R-HQ.cfg`](configs/R-HQ.cfg) · [`R-BR1.cfg`](configs/R-BR1.cfg) · [`R-BR2.cfg`](configs/R-BR2.cfg) | Commented commands to rebuild each router |
| [`configs/SW-USR.cfg`](configs/SW-USR.cfg) · [`SW-SRV.cfg`](configs/SW-SRV.cfg) · [`SW-B1.cfg`](configs/SW-B1.cfg) · [`SW-B2.cfg`](configs/SW-B2.cfg) | The same for the switches |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## The VLSM plan · 10.5.0.0/22

The rows are in the order the subnets were placed: largest first, WAN links last. Each one starts where the previous one ended.

| Network | Hosts needed | Prefix | Subnet ID | First – last host | Broadcast | Usable |
| --- | --- | --- | --- | --- | --- | --- |
| HQ-USERS | 300 | /23 · 255.255.254.0 | 10.5.0.0 | 10.5.0.1 – 10.5.1.254 | 10.5.1.255 | 510 |
| BR1-LAN | 120 | /25 · 255.255.255.128 | 10.5.2.0 | 10.5.2.1 – 10.5.2.126 | 10.5.2.127 | 126 |
| HQ-SERVERS | 50 | /26 · 255.255.255.192 | 10.5.2.128 | 10.5.2.129 – 10.5.2.190 | 10.5.2.191 | 62 |
| BR2-LAN | 25 | /27 · 255.255.255.224 | 10.5.2.192 | 10.5.2.193 – 10.5.2.222 | 10.5.2.223 | 30 |
| WAN-1 | 2 | /30 · 255.255.255.252 | 10.5.2.224 | 10.5.2.225 – 10.5.2.226 | 10.5.2.227 | 2 |
| WAN-2 | 2 | /30 · 255.255.255.252 | 10.5.2.228 | 10.5.2.229 – 10.5.2.230 | 10.5.2.231 | 2 |
| WAN-3 | 2 | /30 · 255.255.255.252 | 10.5.2.232 | 10.5.2.233 – 10.5.2.234 | 10.5.2.235 | 2 |

**Still free:** 10.5.2.236 – 10.5.3.255, 276 addresses. That includes the whole of 10.5.3.0/24, so another LAN of up to 254 hosts fits without touching the plan.

Why largest first? A subnet can only start on a multiple of its own size. Placing the big ones first keeps every following start address aligned, so no gaps appear between them.

## Devices and addressing

Placement rules: the router takes the **first** usable address of each LAN and the PC the **last**. On WAN-1 and WAN-2 R-HQ has the lower address and is the DCE; on WAN-3 R-BR1 has the lower address.

| Device | Interface | Address | Connects to |
| --- | --- | --- | --- |
| R-HQ | Gi0/0 | 10.5.0.1/23 | SW-USR Gi0/1 |
| R-HQ | Gi0/1 | 10.5.2.129/26 | SW-SRV Gi0/1 |
| R-HQ | Se0/0/0 (DCE, 2000000) | 10.5.2.225/30 | R-BR1 Se0/0/0 |
| R-HQ | Se0/0/1 (DCE, 2000000) | 10.5.2.229/30 | R-BR2 Se0/0/0 |
| R-BR1 | Gi0/0 | 10.5.2.1/25 | SW-B1 Gi0/1 |
| R-BR1 | Gi0/1 | 10.5.2.233/30 | R-BR2 Gi0/1 |
| R-BR1 | Se0/0/0 | 10.5.2.226/30 | R-HQ Se0/0/0 |
| R-BR2 | Gi0/0 | 10.5.2.193/27 | SW-B2 Gi0/1 |
| R-BR2 | Gi0/1 | 10.5.2.234/30 | R-BR1 Gi0/1 |
| R-BR2 | Se0/0/0 | 10.5.2.230/30 | R-HQ Se0/0/1 |

| PC | Switch port | Address | Gateway |
| --- | --- | --- | --- |
| PC-USR | SW-USR Fa0/1 | 10.5.1.254/23 | 10.5.0.1 |
| PC-SRV | SW-SRV Fa0/1 | 10.5.2.190/26 | 10.5.2.129 |
| PC-BR1 | SW-B1 Fa0/1 | 10.5.2.126/25 | 10.5.2.1 |
| PC-BR2 | SW-B2 Fa0/1 | 10.5.2.222/27 | 10.5.2.193 |

The routers are Cisco 2911s with an HWIC-2T serial module; the switches are Catalyst 2960-24TTs with no IP address. R-BR1 to R-BR2 is a crossover cable; every other Ethernet link is straight-through.

## Routing

```cisco
! R-HQ: one static route per branch LAN
ip route 10.5.2.0 255.255.255.128 10.5.2.226
ip route 10.5.2.192 255.255.255.224 10.5.2.230

! R-BR1: everything unknown goes to R-HQ
ip route 0.0.0.0 0.0.0.0 10.5.2.225

! R-BR2
ip route 0.0.0.0 0.0.0.0 10.5.2.229
```

R-HQ needs specific routes because its two branches are in different directions. Each branch can use a single default route because R-HQ knows every LAN.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | Every router | `show ip interface brief` | Every interface in the table above up/up |
| 2 | R-HQ | `show ip route` | Two S routes, for 10.5.2.0/25 and 10.5.2.192/27 |
| 3 | Every PC | `ping` the other three PCs | ✔ |
| 4 | PC-BR1 | `tracert 10.5.2.222` | Reaches PC-BR2 through R-HQ |

### Results

**R-HQ's routing table.** Four connected networks, each with its L (/32) line, and the two static routes, shown as `[1/0]`: administrative distance 1, metric 0. "Variably subnetted, 10 subnets, 6 masks" is VLSM seen from the router: /23, /25, /26, /27, /30 and the /32 local routes.

![R-HQ show ip route](images/rhq-routes.png)

**PC-BR1 to PC-BR2.** Four hops, and the trace completes:

![PC-BR1 tracert to PC-BR2](images/br1-tracert.png)

| Hop | Address | Device |
| --- | --- | --- |
| 1 | 10.5.2.1 | R-BR1 Gi0/0, the gateway |
| 2 | 10.5.2.225 | R-HQ Se0/0/0, over WAN-1 |
| 3 | 10.5.2.230 | R-BR2 Se0/0/0, over WAN-2 |
| 4 | 10.5.2.222 | PC-BR2 |

### Why not over WAN-3?

The branches have a direct gigabit link, yet the traffic goes over two serial links. R-BR1 looks up 10.5.2.222 and finds only:

- its connected networks, including WAN-3 itself (10.5.2.232/30), none of which contains .222;
- the default route through R-HQ.

So the default route wins. R-BR1 is *connected* to WAN-3 but has no route that says BR2-LAN is *behind* it. A physical link carries no transit traffic until a route points at it. The same is true in the other direction on R-BR2.

### One route for the whole network

To advertise everything to an ISP as a single route: **10.5.0.0/22** (10.5.0.0 – 10.5.3.255). The highest address in use is 10.5.2.234, the R-BR2 end of WAN-3, so it is inside. A /23 would be too small, because it ends at 10.5.1.255.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Routers finished but no end-to-end test possible (found during review) | The four PCs had not been placed yet | One PC per switch on Fa0/1, last usable address, router as gateway |
| R-BR1 Gi0/0's description says `TO-SW-BR1`, but the switch is called SW-B1 | Typo, cosmetic only | Still in the `.pkt` and the exported config; `configs/R-BR1.cfg` uses `TO-SW-B1` |

## What I learned

- **Sort by size, then place.** Largest to smallest from the start of the block gives a plan with no gaps and leaves the free space in one piece at the end.
- **Count hosts with 2ⁿ − 2.** 120 hosts just fit a /25 (126) and 300 just miss a /24 (254), so they need a /23.
- **A /23 crosses an octet boundary.** 10.5.0.255 and 10.5.1.0 are ordinary host addresses in 10.5.0.0/23.
- **Static routes must match the real mask.** With VLSM every route carries its own mask; a wrong one covers too many or too few addresses.
- **Being connected is not being routed.** WAN-3 is up, but unused until a route needs it.

### Exam-style questions

1. *Smallest subnet for a LAN of 300 hosts?* → **/23.** It gives 510 hosts; a /24 gives only 254.
2. *First /26 after 10.5.2.0/25?* → **10.5.2.128/26.** The /25 ends at .127, and .128 is a multiple of 64.
3. *Two options that waste the fewest addresses on a point-to-point link?* → **/30 and /31.** A /31 uses both of its addresses (RFC 3021), a /30 uses two of four. A /32 is a single address and cannot hold two ends.
4. *Smallest summary that covers 10.5.0.0/23, 10.5.2.0/24 and 10.5.3.0/24?* → **10.5.0.0/22.** It runs exactly from 10.5.0.0 to 10.5.3.255.

## Next steps

- Put WAN-3 to work: direct static routes between the branch LANs, with the path through R-HQ as a floating static backup.
- Re-address the three WAN links as /31s and compare the space used.
