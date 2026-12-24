# Lab 10 — Inter-VLAN Routing 2: Layer 3 Switch, SVIs and a Routed Port

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.1_·_2.1_·_3.3-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

In a campus network the VLAN gateways live on a Layer 3 switch. Here a Catalyst 3560 does three jobs:

- It routes between four VLANs with SVIs.
- It reaches an edge router through a routed port.
- It sends everything unknown to that router with a default route.

An access switch carries the user VLANs to it over a static trunk.

![Topology](topology.svg)

## Objectives

- Turn on routing on a multilayer switch and configure one SVI per VLAN.
- Turn a switch port into a routed port with `no switchport`.
- Use a default route on the L3 switch and a single summary route back on the edge router.
- Know the conditions for an SVI to be up/up.
- Compare L3 switching with router-on-a-stick (Lab 09).

## Files

| File | What it is |
| --- | --- |
| [`intervlan-l3-switch.pkt`](intervlan-l3-switch.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/DSW1.cfg`](configs/DSW1.cfg) · [`ASW1.cfg`](configs/ASW1.cfg) · [`R-EDGE.cfg`](configs/R-EDGE.cfg) | Commented commands to rebuild each device |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| VLAN / link | Subnet | DSW1 | Other |
| --- | --- | --- | --- |
| 10 STAFF | 10.10.10.0/24 | Vlan10 .1 | PC1 .10 (ASW1 Fa0/1) |
| 20 SALES | 10.10.20.0/24 | Vlan20 .1 | PC2 .10 (ASW1 Fa0/2) |
| 40 SERVERS | 10.10.40.0/24 | Vlan40 .1 | SRV1 .10 (DSW1 Fa0/1) |
| 99 MGMT | 10.10.99.0/24 | Vlan99 .1 | ASW1 .2 |
| DSW1 Gi0/1 ↔ R-EDGE Gi0/0 | 10.10.255.0/30 | .2 (routed port) | R-EDGE .1 |
| R-EDGE Lo0 | 8.8.8.8/32 | — | stands in for "the internet" |

| From | To | Cable | Role |
| --- | --- | --- | --- |
| DSW1 Gi0/2 | ASW1 Gi0/1 | Crossover | 802.1Q trunk, native 999, VLANs 10, 20, 99 |
| DSW1 Gi0/1 | R-EDGE Gi0/0 | Straight-through | Routed point-to-point link |
| DSW1 Fa0/1 | SRV1 | Straight-through | Access, VLAN 40 |
| ASW1 Fa0/1 · Fa0/2 | PC1 · PC2 | Straight-through | Access, VLAN 10 · 20 |

DSW1 is a Catalyst 3560-24PS, ASW1 a 2960-24TT and R-EDGE a 2911. VLAN 40 exists only on DSW1, because SRV1 is the only device in it and it's not on the trunk.

## Configuration

```cisco
! DSW1
ip routing                                  ! without this the SVIs are just management addresses

interface Vlan10
 ip address 10.10.10.1 255.255.255.0
interface Vlan20
 ip address 10.10.20.1 255.255.255.0
interface Vlan40
 ip address 10.10.40.1 255.255.255.0
interface Vlan99
 ip address 10.10.99.1 255.255.255.0

interface GigabitEthernet0/1
 no switchport                              ! routed port: no VLAN, an IP of its own
 ip address 10.10.255.2 255.255.255.252

interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q       ! the 3560 also supports ISL, so it has to be set
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99

ip route 0.0.0.0 0.0.0.0 10.10.255.1

! R-EDGE: the whole campus in one line
ip route 10.10.0.0 255.255.0.0 10.10.255.2

! ASW1: a Layer 2 switch, managed in VLAN 99
interface Vlan99
 ip address 10.10.99.2 255.255.255.0
ip default-gateway 10.10.99.1
```

Two details:

- **`encapsulation dot1q`.** The 2960 only knows 802.1Q, so it never asks for it. The 3560 also supports ISL and won't accept `switchport mode trunk` until the encapsulation is chosen.
- **The summary on R-EDGE.** `10.10.0.0/16` covers every VLAN and the /30. The DSW1–R-EDGE link is the more specific connected route on R-EDGE, so that link is never sent back to DSW1.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | DSW1 | `show ip route` | Four SVIs and Gi0/1 as **C**, default route as **S\*** |
| 2 | PC1 | `ping 8.8.8.8` | ✔ |
| 3 | PC1 | `tracert 10.10.40.10` | DSW1, then SRV1 |
| 4 | ASW1 | `ping 8.8.8.8` | ✔ through its default gateway |
| 5 | DSW1 | `show interfaces gi0/1 switchport` | `Switchport: Disabled` |

### Results

**DSW1's routing table.** The SVIs show up as ordinary connected routes (**C**), just like router interfaces. The routed port Gi0/1 is listed next to them. The default route makes 10.10.255.1 the gateway of last resort.

![DSW1 show ip route](images/dsw1-routes.png)

**PC1.** The ping to 8.8.8.8 works. Its TTL of 254 is 255 minus the one hop through DSW1 on the way back. The tracert to SRV1 has two lines: DSW1's Vlan10 address, then the server.

![PC1 ping 8.8.8.8 and tracert to SRV1](images/pc1-ping-tracert.png)

### Compared with router-on-a-stick

The hop count is the same as in Lab 09: one routing device between two VLANs. What changes is **where the routing happens**.

- With ROAS, a frame from VLAN 10 goes up the trunk to the router and comes back down the same trunk in VLAN 20. The trunk carries every inter-VLAN packet twice.
- With an L3 switch, the packet is routed inside DSW1, in hardware, and only leaves on the port it needs. SRV1 is plugged straight into DSW1, so PC1 → SRV1 never shares a link with return traffic.

## SVI experiment (not run, expected result)

I didn't run this part, so there is no screenshot. This is the documented IOS behaviour. An SVI is up/up only when **the VLAN exists**, **at least one port in it is up** (an access port, or a trunk forwarding that VLAN) and the SVI isn't shut down.

| Step | `show ip interface brief` for Vlan30 | Why |
| --- | --- | --- |
| `interface vlan 30` + IP, VLAN 30 not created | down / down | The VLAN doesn't exist |
| `vlan 30` created, no ports in it | down / down | No active port in the VLAN |
| A port in VLAN 30 with a PC connected | **up / up** | All conditions met |

**The routed port** (guide task 7): `show interfaces gi0/1 switchport` prints `Switchport: Disabled`. A routed port belongs to no VLAN, so access and trunk VLAN commands don't apply to it. Typing `switchport` turns it back into a Layer 2 port and removes its IP address.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| ASW1 can't ping 8.8.8.8 or other VLANs | No `ip default-gateway` on ASW1 | `ip default-gateway 10.10.99.1` (fixed during the lab) |
| SVIs up/up, but no ping between VLANs | `ip routing` missing on the L3 switch | `ip routing` |
| `switchport mode trunk` rejected on the 3560 | Encapsulation not set on a switch that also does ISL | `switchport trunk encapsulation dot1q` first |
| An SVI stays down | VLAN missing, or no up port in it | Create the VLAN, connect a port |

## What I learned

- **An L3 switch is a switch and a router in one box.** `ip routing` turns it on, and SVIs are its router interfaces.
- **An SVI needs a living VLAN under it:** the VLAN must exist and have at least one up port.
- **`no switchport` makes a port a router interface,** which is the clean way to connect an L3 switch to a router.
- **One default route out, one summary route in** is all the static routing a single-exit campus needs.
- **Every switch managed from another subnet needs a gateway.** That was the one fix in this lab, as in Lab 09.

### Exam-style questions

1. *Which two conditions are needed for an SVI to be up/up?* → **The VLAN is defined on the switch** and **at least one port in the VLAN is up.** `ip default-gateway`, VTP mode and a trunk port are not required.
2. *What happens when `no switchport` is entered on an L3 switch port?* → **It becomes a routed port and can take an IP address.**
3. *SVIs are configured and all up/up, but pings between VLANs fail. Most likely missing?* → **`ip routing`.** `encapsulation dot1Q` is a router subinterface command, and trunking or PortFast don't route anything.
4. *An advantage of a multilayer switch over ROAS?* → **Routing is done in hardware, and one uplink doesn't become the bottleneck.**

## Next steps

- Run the SVI experiment and add the three `show ip interface brief` outputs.
- Shut the unused ports on DSW1 and ASW1, and add `switchport nonegotiate` to the trunk.
- Lab 11: discover this kind of topology with CDP and LLDP alone.
