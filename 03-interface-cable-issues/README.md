# Lab 03 — Interface and Cable Problems: Duplex, Speed, Status Codes

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-1.3_·_1.4-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A router, two switches and two PCs in one subnet. The SW1–SW2 link is the test bench: I break it on purpose with the wrong cable, a speed mismatch, a duplex mismatch and a shutdown, read the symptoms in `show interfaces status` and `show ip interface brief`, and then fix it. The lab ends by reading a full `show interfaces` output line by line, the way the exam asks for it.

![Topology](topology.svg)

## Objectives

- Pick the right copper cable (straight-through vs crossover) and know what auto-MDIX does.
- Recognise each interface state: **administratively down**, **down/down (notconnect)**, **up/down**, **err-disabled**.
- Cause and recognise a **speed mismatch** and a **duplex mismatch**, and know which counters each one drives up.
- Read BW, MTU, duplex, speed, MAC and the error counters from `show interfaces`.
- Document ports with descriptions and shut every unused port.

## Files

| File | What it is |
| --- | --- |
| [`interface-cable-issues.pkt`](interface-cable-issues.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`configs/SW1.cfg`](configs/SW1.cfg) · [`configs/SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each device, plus the fault experiments |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| Device | Model | Interface | Address | Gateway |
| --- | --- | --- | --- | --- |
| R1 | Cisco 2911 | Gi0/0 | 192.168.3.1/24 | — |
| SW1 | Catalyst 2960-24TT | Vlan1 | 192.168.3.2/24 | 192.168.3.1 |
| SW2 | Catalyst 2960-24TT | Vlan1 | 192.168.3.3/24 | 192.168.3.1 |
| PC1 | PC-PT | Fa0 | 192.168.3.11/24 | 192.168.3.1 |
| PC2 | PC-PT | Fa0 | 192.168.3.12/24 | 192.168.3.1 |

### Cabling

| Link | Cable | Why |
| --- | --- | --- |
| R1 Gi0/0 ↔ SW1 Gi0/1 | Straight-through | Router ↔ switch: different device types |
| SW1 Fa0/24 ↔ SW2 Fa0/24 | **Crossover** | Switch ↔ switch: same device type |
| SW1 Fa0/1 ↔ PC1 · SW2 Fa0/1 ↔ PC2 | Straight-through | Switch ↔ host |

## Configuration

Almost everything here is plain interface work. The parts worth showing:

```cisco
! SW1 (SW2 is the same with .3). The Vlan1 SVI starts shut down.
interface Vlan1
 ip address 192.168.3.2 255.255.255.0
 no shutdown
ip default-gateway 192.168.3.1
!
interface FastEthernet0/24
 description ## TO-SW2 ##
!
! Every unused port off
interface range FastEthernet0/2 - 23
 shutdown
interface GigabitEthernet0/2
 shutdown
```

The fault experiments are listed at the bottom of [`SW1.cfg`](configs/SW1.cfg) and [`SW2.cfg`](configs/SW2.cfg). Each one was undone afterwards, so the saved lab has both Fa0/24 ports back on auto speed and auto duplex.

## Fault table

Every experiment was run on the SW1 Fa0/24 ↔ SW2 Fa0/24 link, with PC1 pinging PC2 across it.

| Experiment | SW1 Fa0/24 | SW2 Fa0/24 | Message / counter | Ping PC1 → PC2 |
| --- | --- | --- | --- | --- |
| **Straight-through cable** | notconnect · down/down (red link) | notconnect · down/down | No link light, no counters move. A real switch with auto-MDIX would swap the pairs and bring the link up | ✘ |
| **Speed 10 / 100** | notconnect · down/down | notconnect · down/down | `%LINK-5-CHANGED … changed state to down`. No link at all, so no error counters | ✘ |
| **Duplex half / full** (both 100) | connected · **half** | connected · full | `%CDP-4-DUPLEX_MISMATCH: duplex mismatch discovered on FastEthernet0/24 (not full duplex), with SW2 FastEthernet0/24 (full duplex)`. **Late collisions** rise on SW1 (half side); SW2 (full side) sees **CRC / runts** | ✔ but slow and lossy under load |
| **SW2 shutdown** | notconnect · down/down | **disabled** · administratively down/down | `%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down` on SW2 | ✘ |

Two things this table shows:

- **A speed mismatch kills the link, a duplex mismatch doesn't.** With different speeds the two ends can't even agree on a signal, so both go down/down. With different duplex settings the link comes up and passes traffic, which is exactly what makes it hard to spot. **CDP** is the protocol that notices it, because each side advertises its own duplex setting in its CDP messages.
- **The shut side and the far side report different states.** Only the side with `shutdown` in its config says *administratively down* (`disabled` in `show interfaces status`). The other side just loses the link and says *down/down* (`notconnect`). That is how you know which end to fix.

Packet Tracer doesn't simulate collisions or bit errors on Ethernet, so the counters stay at 0 there. The counter column says which counter would rise on real hardware.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | PC1, PC2, SW1, SW2, R1 | `ping` every other address | ✔ every pair |
| 2 | SW1, SW2, R1 | `show interfaces description` | Descriptions on every connected port |
| 3 | SW1 | `show interfaces status` | Fa0/1, Fa0/24, Gi0/1 *connected*; every other port *disabled* |
| 4 | R1 | `show interfaces gigabitEthernet 0/0` | up/up, 0 input errors, 0 CRC |

### Results

**SW1 `show interfaces status`.** The three connected ports carry their descriptions and auto-negotiated **a-full / a-100**: the `a-` prefix means the value was negotiated, not set by hand. Fa0/2–23 and Gi0/2 show **disabled**, which is how this command prints an interface with `shutdown` in its config.

![SW1 show interfaces status](images/sw1-interfaces-status.png)

**R1 `show interfaces gigabitEthernet 0/0`.**

![R1 show interfaces Gi0/0](images/r1-show-interfaces-gi0-0.png)

| Field | Value | What it means |
| --- | --- | --- |
| Status | up, line protocol is up | Layer 1 and Layer 2 both fine |
| MAC address | 0002.1676.9201 (bia the same) | Burned-in address, not overridden |
| MTU | 1500 bytes | Ethernet default |
| BW | 1000000 Kbit | The *configured* bandwidth (used by routing metrics), not the real speed |
| Duplex / speed | Full Duplex, 100Mbps | What was actually negotiated with SW1 |
| Packets | 8 input, 8 output (1024 bytes each way) | Counters since the last reset; 1 interface reset |
| Errors | 0 input errors, 0 CRC, 0 runts, 0 giants, 0 collisions, 0 late collision | A clean link |

Note the BW/speed difference: the router reports a 1 Gb/s **bandwidth** but runs at **100 Mb/s**. Packet Tracer negotiates this router–switch link at 100 Mb/s (SW1 shows Gi0/1 as a-100 too). `bandwidth` is only a number for routing protocols and QoS; the speed line is the truth.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| PCs and R1 couldn't ping the switches (found during review of this lab) | `interface Vlan1` had no address and was `shutdown` (the default) | `ip address …` + `no shutdown` under Vlan1, and `ip default-gateway 192.168.3.1` |
| Gi0/2 on SW1 still showed *notconnect* after "shut all unused ports" | Only Fa0/2–23 had been shut | `shutdown` on Gi0/2 too |
| SW1–SW2 link stays red with a straight-through cable | Switch ↔ switch needs crossover; Packet Tracer doesn't emulate auto-MDIX here | Crossover cable |
| CRC / late-collision counters stay at 0 during the duplex test | Packet Tracer doesn't simulate them | Read the CDP message instead |

## What I learned

- **Read the status pair left to right: Layer 1, then Layer 2.** *administratively down/down* means someone typed `shutdown`. *down/down* is physical: no cable, the far side shut, or a speed mismatch. *up/down* means the wire is fine but Layer 2 isn't (on serial links: encapsulation or keepalives). *err-disabled* means a security feature such as port security or BPDU Guard shut the port.
- **Speed can be sensed, duplex can't.** If one side is fixed and the other is auto, the auto side still detects the speed from the signal but can't learn the duplex. On a 10/100 port it falls back to half, so fixing one side to full duplex is a classic way to create a duplex mismatch.
- **Late collisions point to duplex.** Only a half-duplex port counts collisions, and a collision after the first 64 bytes should never happen on a healthy segment. Rising late collisions on one side and CRC errors on the other are the signature of a duplex mismatch.
- **Runts, giants and CRC point to the cable** or electrical noise: frames shorter than 64 bytes, longer than the maximum, or with a bad checksum.
- **Cabling rules.** Like devices (switch–switch, router–router, router–PC) use crossover; unlike devices use straight-through. Auto-MDIX makes either one work. Copper UTP reaches 100 m. Multimode fiber has a thicker core, uses LEDs or VCSELs, and is cheaper but shorter-reach. Single-mode fiber has a thin core, uses lasers and reaches kilometres.
- **Descriptions and shut ports are cheap documentation and security.** `show interfaces status` immediately shows which port goes where, and a disabled port can't be used by someone who plugs in a cable.

### Exam-style questions

1. *A port's late-collision counter keeps rising. Most likely cause?* → **Duplex mismatch.**
2. *`show ip interface brief` shows "administratively down / down". What does that mean?* → **The interface has `shutdown` in its config.**
3. *Switch A's port is fixed to `speed 100` and `duplex full`; Switch B's port is auto. What does B end up with?* → **100/half.** B senses 100 Mb/s from the signal but gets no duplex information, so a 10/100 port falls back to half duplex, and the link has a duplex mismatch.
4. *Which is true of multimode fiber?* → **It has a thicker core and is used over short distances.** Single-mode is the one with lasers, a thin core and long reach, and no fiber is affected by electromagnetic interference.

## Next steps

- A screenshot of the `%CDP-4-DUPLEX_MISMATCH` console message.
- Repeat the auto vs fixed experiment (question 3) and confirm it with `show interfaces status` on both switches.
