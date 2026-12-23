# Lab 09 — Inter-VLAN Routing 1: Router-on-a-Stick and the Legacy Method

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.1_·_2.2_·_3.3-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Hosts in different VLANs need a router to talk to each other. This lab routes between VLANs in two ways, side by side in one file:

- **Site A** uses router-on-a-stick (ROAS): one trunk to the router and a subinterface per VLAN.
- **Site B** uses the legacy method: one router port and one cable per VLAN.

The two routers are then joined and each reaches the other site with a summary static route.

![Topology](topology.svg)

## Objectives

- Configure 802.1Q subinterfaces on a router, including a native VLAN subinterface.
- Trunk the switch port facing the router.
- Route between VLANs with one router port per VLAN, and compare the two designs.
- Join two sites and reach the remote subnets with as few static routes as possible.
- Manage a switch from another VLAN through its default gateway.

## Files

| File | What it is |
| --- | --- |
| [`intervlan-roas-legacy.pkt`](intervlan-roas-legacy.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`R2.cfg`](configs/R2.cfg) · [`SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each device |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| Site | VLAN | Name | Subnet | Gateway | Host |
| --- | --- | --- | --- | --- | --- |
| A | 10 | STAFF | 10.9.10.0/24 | R1 Gi0/0.10 .1 | PC-A1 .10 |
| A | 20 | SALES | 10.9.20.0/24 | R1 Gi0/0.20 .1 | PC-A2 .10 |
| A | 99 | MGMT (native) | 10.9.99.0/24 | R1 Gi0/0.99 .1 | SW1 .2 |
| B | 110 | STAFF-B | 10.9.110.0/24 | R2 Gi0/0 .1 | PC-B1 .10 |
| B | 120 | SALES-B | 10.9.120.0/24 | R2 Gi0/1 .1 | PC-B2 .10 |
| — | — | R1–R2 link | 10.9.255.0/30 | R1 .1, R2 .2 | — |

| From | To | Cable | Role |
| --- | --- | --- | --- |
| R1 Gi0/0 | SW1 Gi0/1 | Straight-through | 802.1Q trunk, native VLAN 99 |
| R2 Gi0/0 | SW2 Fa0/23 | Straight-through | Access, VLAN 110 |
| R2 Gi0/1 | SW2 Fa0/24 | Straight-through | Access, VLAN 120 |
| R1 Gi0/1 | R2 Gi0/2 | Crossover | Routed link |
| SW1 Fa0/1 · Fa0/2 | PC-A1 · PC-A2 | Straight-through | Access, VLAN 10 · 20 |
| SW2 Fa0/1 · Fa0/2 | PC-B1 · PC-B2 | Straight-through | Access, VLAN 110 · 120 |

The routers are Cisco 2911s and the switches Catalyst 2960-24TTs.

## Configuration

### Site A: router-on-a-stick

```cisco
! R1
interface GigabitEthernet0/0
 no shutdown                       ! the subinterfaces depend on it
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.9.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.9.20.1 255.255.255.0
interface GigabitEthernet0/0.99
 encapsulation dot1Q 99 native     ! untagged frames belong here
 ip address 10.9.99.1 255.255.255.0

! SW1
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
interface Vlan99
 ip address 10.9.99.2 255.255.255.0
ip default-gateway 10.9.99.1
```

`encapsulation dot1Q` has to come before the IP address: it tells the subinterface which tag it owns. The router doesn't speak DTP, so the switch side is set to `trunk` statically. The native VLAN has to match on both ends: `native` on the router subinterface, `native vlan 99` on the switch.

### Site B: one port per VLAN

```cisco
! R2: an ordinary routed port per VLAN
interface GigabitEthernet0/0
 ip address 10.9.110.1 255.255.255.0
interface GigabitEthernet0/1
 ip address 10.9.120.1 255.255.255.0

! SW2: the router ports are access ports
interface FastEthernet0/23
 switchport mode access
 switchport access vlan 110
interface FastEthernet0/24
 switchport mode access
 switchport access vlan 120
```

No trunk and no tags. The router doesn't know about VLANs at all, it just sees two separate LANs.

### Joining the sites

```cisco
! R1: 10.9.96.0/19 = 10.9.96.0 – 10.9.127.255, covers VLAN 110 and 120
ip route 10.9.96.0 255.255.224.0 10.9.255.2

! R2: 10.9.0.0/19 = 10.9.0.0 – 10.9.31.255, covers VLAN 10 and 20
ip route 10.9.0.0 255.255.224.0 10.9.255.1
```

One summary line per router. 110 and 120 both fall in the 96–127 block, and 10 and 20 both fall in 0–31.

The /19 on R1 also covers R1's own 10.9.99.0/24. That causes no problem: the connected /24 is a longer match and wins.

**Known gap.** R2's /19 doesn't include **10.9.99.0/24**, the Site A management subnet. Site B can reach both Site A PC VLANs, but not SW1 or R1 Gi0/0.99. Adding `ip route 10.9.99.0 255.255.255.0 10.9.255.1` on R2 would close the gap.

One summary covering 10, 20 and 99 would have to be a /17 (10.9.0.0 – 10.9.127.255). Combined with R1's /19, that would bounce packets for unused addresses such as 10.9.100.x between the two routers until their TTL runs out. The second, exact route is the cleaner fix.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show ip interface brief` | Gi0/0 up without an address, three subinterfaces up/up |
| 2 | R1 | `show vlans` | Each subinterface with its VLAN ID, VLAN 99 marked native |
| 3 | SW1 | `show interfaces trunk` | Gi0/1 trunking, native 99 |
| 4 | PC-A1 | `ping 10.9.20.10` | ✔ between VLANs through R1 |
| 5 | PC-B1 | `ping 10.9.120.10` | ✔ between VLANs through R2 |
| 6 | PC-A1 | `tracert 10.9.120.10` | R1 → R2 → PC-B2 |

### Results

**R1.** The physical interface has no address and only carries the subinterfaces:

![R1 show ip interface brief](images/r1-subinterfaces.png)

The command for item 2 is `show vlans`, with an **s**. On a router, `show vlan` without the s prints an empty switch-style VLAN table, which is what I captured first. That part of the screenshot is cut off.

**SW1.** The trunk to R1 with native VLAN 99. VLANs 1, 10, 20 and 99 exist on SW1 and are forwarding:

![SW1 show interfaces trunk](images/sw1-trunk.png)

**PC-A1 to PC-B2.** VLAN 10 at Site A to VLAN 120 at Site B, through both routers:

![PC-A1 tracert to PC-B2](images/pc-a1-tracert.png)

## Faults

I didn't run these two. The results below are the expected IOS behaviour.

**R1 Gi0/0.20 set to `encapsulation dot1Q 21` by mistake**

- PC-A2's frames arrive at R1 tagged 20, and no subinterface owns tag 20, so R1 drops them. R1's own replies leave tagged 21, a VLAN SW1 doesn't have. PC-A2 loses its gateway.
- `show ip interface brief` still shows Gi0/0.20 **up/up** with the right IP, so it doesn't reveal the problem.
- `show vlans` (or `show running-config`) does: it lists the subinterface under VLAN 21.
- Fix: `encapsulation dot1Q 20` on Gi0/0.20.

**R1 Gi0/0 shut down**

- Every subinterface goes down with it. They're logical parts of the physical port and can't be up without it.
- All three Site A VLANs lose their gateway at once.
- `no shutdown` on Gi0/0 brings them all back.

## Comparing the three methods

| | Legacy (port per VLAN) | Router-on-a-stick | Layer 3 switch (SVI) |
| --- | --- | --- | --- |
| Router ports | One per VLAN | One for all VLANs | None, the switch routes |
| Switch ports | One per VLAN | One trunk | None, routing is internal |
| Scaling | Poor: 10 VLANs = 10 cables and 20 ports | Good, up to the link's bandwidth | Best |
| Performance | Full link speed per VLAN | All inter-VLAN traffic shares one link, in and out | Hardware forwarding at wire speed |
| Single point of failure | One link per VLAN | The one trunk and router port | The switch itself |
| Typical use | Labs, very small sites | Small branches | Campus networks (Lab 10) |

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| SW1 can't ping PCs in VLAN 10 and 20 | No `ip default-gateway` on SW1 | `ip default-gateway 10.9.99.1` (added during the lab) |
| Site B can't reach 10.9.99.0/24 | R2's /19 summary ends at 10.9.31.255 | Second route for 10.9.99.0/24 on R2 (not added) |
| One VLAN loses its gateway, interfaces all up/up | Wrong VLAN in `encapsulation dot1Q` | Check with `show vlans` |
| All Site A VLANs down at once | Physical interface under the subinterfaces is shut | `no shutdown` on Gi0/0 |

## What I learned

- **A subinterface is a VLAN-tagged slice of one physical port.** `encapsulation dot1Q` binds it to a VLAN, and it can't be up when the physical port is down.
- **The legacy method needs no VLAN awareness on the router,** but every VLAN costs one router port and one switch port.
- **A summary route has to be checked against every subnet it should cover.** R2's /19 covers VLAN 10 and 20 but misses VLAN 99.
- **A switch needs a default gateway** to answer anything outside its own management subnet.
- **`show vlans`, not `show vlan`, on a router.**

### Exam-style questions

1. *Which command is required on a ROAS subinterface before it gets an IP address?* → **`encapsulation dot1Q <vlan>`.** `switchport mode trunk` and `no switchport` are switch commands, and `ip routing` is for L3 switches.
2. *The main physical interface of a ROAS router is shut down. What about the subinterfaces?* → **They all go down.**
3. *PCs on the same switch but in different VLANs can't ping each other. Which two could cause it?* → **A wrong VLAN number on the router subinterface**, and **the switch port facing the router is in access mode** (only one VLAN gets through, untagged). MAC OUIs, a missing `ip default-gateway` on the switch and DNS don't affect PC-to-PC routing.
4. *The main disadvantage of router-on-a-stick?* → **All inter-VLAN traffic shares one physical link.** It goes up the trunk to the router and back down the same link.

## Next steps

- Add the 10.9.99.0/24 route on R2 and test PC-B1 → SW1.
- Run the two faults in PT and add the output of `show vlans`.
- Lab 10: route the same VLANs on a Layer 3 switch with SVIs.
