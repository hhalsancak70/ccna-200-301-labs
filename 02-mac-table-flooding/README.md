# Lab 02 — How a Switch Decides: MAC Table, Flooding and a Hub

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.1_·_1.13_·_2.1-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Two switches, a hub and five PCs, all in one subnet with no router. The lab follows single frames in Simulation mode. It shows how a switch learns MAC addresses, floods frames it can't place yet, and filters frames that don't need to leave a port, and how a hub simply repeats every frame out every port.

![Topology](topology.svg)

## Objectives

- Watch a switch build its MAC address table from **source** MAC addresses.
- See an ARP request (broadcast) flooded, and the unicast reply forwarded out one port only.
- Compare a hub, which repeats everything to everyone, with a switch, which forwards or filters per frame.
- Read the MAC table: several MACs behind one port, MACs learned over the inter-switch link, and a **static** entry.
- Count collision domains and broadcast domains in a mixed hub/switch network.

## Files

| File | What it is |
| --- | --- |
| [`mac-table-flooding.pkt`](mac-table-flooding.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/SW1.cfg`](configs/SW1.cfg) · [`configs/SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each switch |
| [`configs/SW1_running-config.txt`](configs/SW1_running-config.txt) · [`configs/SW2_running-config.txt`](configs/SW2_running-config.txt) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| Device | Model | Port | Address | MAC |
| --- | --- | --- | --- | --- |
| SW1 | Catalyst 2960-24TT | Vlan1 | 192.168.2.2/24 | — |
| SW2 | Catalyst 2960-24TT | Vlan1 | 192.168.2.3/24 | base MAC 0001.c7ba.d8db |
| HUB1 | Hub-PT | — | — | — |
| PC-A | PC-PT | HUB1 → SW1 Fa0/1 | 192.168.2.11/24 | 00e0.b05b.3467 |
| PC-B | PC-PT | HUB1 → SW1 Fa0/1 | 192.168.2.12/24 | 00e0.a3c8.294c |
| PC-C | PC-PT | SW1 Fa0/3 | 192.168.2.13/24 | 00e0.b0dd.0b65 |
| PC-D | PC-PT | SW1 Fa0/4 | 192.168.2.14/24 | 00d0.ff59.dc59 |
| PC-E | PC-PT | SW2 Fa0/1 | 192.168.2.15/24 | 0002.1708.07b8 |

SW1 Gi0/1 ↔ SW2 Gi0/1 joins the switches. All cables are copper straight-through. Everything is in VLAN 1.

## Configuration

The switches need very little: a hostname, a management address, and on SW1 one static MAC entry.

```cisco
! Both switches (SW2: .3). A switch's Vlan1 SVI starts shut down.
interface Vlan1
 ip address 192.168.2.2 255.255.255.0
 no shutdown
!
! SW1 only: PC-D's MAC pinned to Fa0/4, never ages out
mac-address-table static 00d0.ff59.dc59 vlan 1 interface FastEthernet0/4
```

The lab also asked for a 60-second aging time. Packet Tracer's 2960 doesn't accept `mac address-table aging-time`, so SW1 keeps the IOS default of **300 seconds**.

## How SW1 handled each frame

I started from an empty table (`clear mac address-table dynamic`), with only the static PC-D entry left.

| Event | SW1 sent it out of | SW1 added to its MAC table |
| --- | --- | --- |
| PC-C → PC-E ARP request (broadcast `ffff.ffff.ffff`) | **Flooded**: Fa0/1 (hub, so PC-A and PC-B both get it), Fa0/4, Gi0/1. Every port except Fa0/3, where it came in | PC-C `00e0.b0dd.0b65` on Fa0/3 |
| PC-E → PC-C ARP reply (unicast) | Only **Fa0/3**: PC-C is already in the table | PC-E `0002.1708.07b8` on Gi0/1 |
| PC-C → PC-E ping (ICMP echo and reply) | Echo only out **Gi0/1**, reply only out **Fa0/3** | Nothing new; both entries are refreshed |
| PC-A → PC-B ping | HUB1 repeats every frame out all its ports, so PC-B **and SW1** see all of it. SW1 floods the ARP broadcast to Fa0/3, Fa0/4 and Gi0/1. The unicast frames are for a MAC that sits behind Fa0/1, the port they came in on, so SW1 **filters** (drops) them | PC-A `00e0.b05b.3467` and PC-B `00e0.a3c8.294c`, both on Fa0/1 |

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | SW1 | `clear mac address-table dynamic` → `show mac address-table` | Only the STATIC entry, plus whatever arrives on Gi0/1 from SW2 itself |
| 2 | All PCs | `ping` each other | ✔ every pair, same subnet, no gateway needed |
| 3 | SW1 | `show mac address-table` | Two MACs on Fa0/1, one on Fa0/3, the STATIC PC-D on Fa0/4, PC-E and SW2's own MACs on Gi0/1 |
| 4 | SW1 | `show mac address-table aging-time` | 300 seconds (default) |

### Results

**Right after clearing.** No PC is in the table yet. Two entries are left: the **STATIC** PC-D entry, which `clear … dynamic` doesn't touch, and `00d0.bc36.e219` on Gig0/1. That MAC belongs to SW2's own Gi0/1 port. SW2 keeps sending spanning-tree BPDUs (and CDP) out of that port, so SW1 relearns it within seconds, even with no user traffic.

![MAC table after clear](images/mac-table-before.png)

**After every PC has pinged.** Seven entries:

- **Fa0/1:** two MACs, PC-A and PC-B, because the hub puts both behind one switch port.
- **Fa0/3:** PC-C.
- **Fa0/4:** PC-D, still **STATIC**.
- **Gig0/1:** three MACs that all live beyond the uplink: PC-E (`0002.1708.07b8`), SW2's Gi0/1 port (`00d0.bc36.e219`), and SW2's base MAC (`0001.c7ba.d8db`), which its Vlan1 SVI uses once it is up.

![MAC table after pings](images/mac-table-after.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| The switches had their IP addresses but couldn't be pinged (found during review of this lab) | `interface Vlan1` is `shutdown` by default on a switch | `no shutdown` under `interface Vlan1` |
| `mac address-table aging-time 60` rejected | Not implemented on Packet Tracer's 2960 | Left at the default 300 s |
| `clear mac address-table dynamic` leaves an entry behind | That entry is STATIC: only `no mac-address-table static …` removes it | Expected behaviour |

## What I learned

- **A switch learns from the source and forwards on the destination.** Every frame teaches SW1 where its *sender* is. Whether SW1 floods, forwards or filters depends on the *destination* MAC.
- **Unknown unicast and broadcast both get flooded,** to every port in the VLAN except the one the frame came in on. The ARP request is flooded because it is a broadcast. The first frame to a MAC that isn't in the table yet would be flooded too.
- **Filtering is a decision too.** When PC-A pings PC-B, the hub hands SW1 a copy of every frame. SW1 sees that PC-B sits behind Fa0/1, the same port the frame arrived on, and drops it instead of sending it anywhere.
- **One switch port can hold many MACs.** Fa0/1 shows both hub PCs, and Gi0/1 shows everything reachable through SW2. The MAC table maps addresses to the *next* port, not to the end device's own cable.
- **Static entries don't age out and don't move.** PC-D's entry survives `clear mac address-table dynamic`. If PC-D were plugged into another port, SW1 would keep sending its frames to Fa0/4 until the static entry is removed. I skipped that experiment in this lab.
- **Collision vs. broadcast domains.** There are **5 collision domains**: SW1 Fa0/1 (the hub with PC-A and PC-B is one shared domain), SW1 Fa0/3, SW1 Fa0/4, the SW1–SW2 link, and SW2 Fa0/1. There is **1 broadcast domain**, because everything is in VLAN 1 and there is no router. A hub can only work half duplex, so SW1 Fa0/1 has to run half duplex as well; every other link here is full duplex.

### Exam-style questions

1. *Which field does a switch use to add an entry to its MAC table?* → **Source MAC**.
2. *A unicast frame arrives whose destination MAC is not in the table. What does the switch do?* → **It sends it out every port in the same VLAN except the one it came in on.**
3. *A router has a switch on each of two LAN interfaces. Each switch has 4 PCs, and one switch also has a hub with 3 PCs. How many broadcast domains?* → **2**, one per router interface. Hubs and switches don't split broadcast domains.
4. *Default aging time for dynamic MAC entries on Cisco switches?* → **300 seconds**.

## Next steps

- A Simulation-mode screenshot of the ARP request being flooded, with the event list visible.
- The static-entry experiment: move PC-D to Fa0/5 with the static entry still in place, watch the ping fail, then remove the entry.
- `show interfaces fa0/1` on SW1 to confirm half duplex toward the hub.
