# Lab 11 — CDP and LLDP Neighbor Discovery

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.3-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

CDP and LLDP tell you who is on the other end of a cable: the device name, its port, its IP address and its model. This lab covers three jobs:

- Map a small network using nothing but the neighbour tables.
- Compare Cisco's CDP with the IEEE standard LLDP.
- Turn both off where they leak information: the port facing the ISP, a whole switch, and the transmit side of a PC port.

![Topology](topology.svg)

## Objectives

- Read `show cdp neighbors`, `show cdp neighbors detail` and `show lldp neighbors`.
- Know the defaults: CDP on, 60 s / 180 s. LLDP off, 30 s / 120 s.
- Turn CDP off per port (`no cdp enable`) and per device (`no cdp run`).
- Turn LLDP on (`lldp run`) and control transmit and receive separately per port.
- Know why these protocols are turned off on untrusted ports.

## Files

| File | What it is |
| --- | --- |
| [`cdp-lldp.pkt`](cdp-lldp.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`R2.cfg`](configs/R2.cfg) · [`ISP.cfg`](configs/ISP.cfg) · [`SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) · [`SW3.cfg`](configs/SW3.cfg) | Commented commands to rebuild each device |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| Device | Interface | Address | Gateway |
| --- | --- | --- | --- |
| ISP | Gi0/0 | 203.0.113.1/30 | — |
| R1 | Gi0/0 · Gi0/1 · Gi0/2 | 203.0.113.2/30 · 10.11.1.1/24 · 10.11.2.1/24 | — |
| SW1 · SW3 | Vlan1 | 10.11.1.2 · 10.11.1.3 /24 | 10.11.1.1 |
| SW2 | Vlan1 | 10.11.2.2/24 | 10.11.2.1 |
| R2 | Gi0/0 | 10.11.2.10/24 | static route to 10.11.1.0/24 via R1 |
| PC1 | Fa0 | 10.11.1.10/24 | 10.11.1.1 |

| From | To | Role |
| --- | --- | --- |
| ISP Gi0/0 | R1 Gi0/0 | Internet edge, CDP and LLDP off on R1's side |
| R1 Gi0/1 · Gi0/2 | SW1 Gi0/1 · SW2 Gi0/1 | One /24 per switch |
| SW1 Fa0/24 | SW3 Fa0/23 | Static trunk |
| SW2 Gi0/2 | R2 Gi0/0 | R2 sits as a host on 10.11.2.0/24 |
| SW1 Fa0/1 | PC1 | LLDP receive only |

The routers are 2911s and the switches 2960-24TTs. The ISP has no route to 10.11.0.0, so it's left out of the reachability test.

## Configuration

```cisco
! Every device: LLDP is off by default on Cisco gear
lldp run

! R1, port facing the ISP: tell the provider nothing
interface GigabitEthernet0/0
 no cdp enable
 no lldp transmit
 no lldp receive

! SW1, PC port: still learn what is plugged in, but don't advertise
interface FastEthernet0/1
 no lldp transmit

! SW3: CDP off on the whole switch
no cdp run

! R2 is a host on SW2's subnet and needs a way back to PC1
ip route 10.11.1.0 255.255.255.0 10.11.2.1
```

Two details:

- **CDP is on by default, LLDP is off.** The only CDP command here is a *removal*, while LLDP needs `lldp run` on every device before it shows anything.
- **`no cdp enable` vs `no cdp run`.** The first works per interface (R1 Gi0/0). The second turns CDP off on the whole device (SW3). LLDP has no single per-port off switch. You turn off transmit and receive separately.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | PC1 | `ping 10.11.2.10` | ✔ (after R2's return route) |
| 2 | R1 | `show cdp neighbors detail` | SW1 and SW2 with IP, platform and IOS version. No ISP |
| 3 | R1 | `show lldp neighbors` | SW1 and SW2, capability **B** |
| 4 | R1 | `show cdp interface` | Gi0/1 and Gi0/2 listed, **Gi0/0 missing** |
| 5 | SW1 | `show cdp neighbors` | R1 only. SW3 is gone (CDP off there) |
| 6 | SW1 | `show lldp neighbors` | R1 **and** SW3 |

### Results

**R1: `show cdp neighbors detail`.** Detail is the version that shows the neighbour's **IP address**, plus its platform, IOS image and duplex. Both switches appear with their Vlan1 addresses, 10.11.1.2 and 10.11.2.2. The ISP is missing because CDP is off on Gi0/0.

![R1 show cdp neighbors detail](images/r1-cdp-neighbors-detail.png)

**R1: `show lldp neighbors` and `show cdp interface`.**

- **LLDP:** it finds the same two switches, but their capability is **B** (Bridge). In LLDP, **S means Station**, an end host. In CDP, S means Switch.
- **`show cdp interface`:** Gi0/0 isn't listed at all. That's how `no cdp enable` shows up. The timers are still the defaults, 60 s and 180 s (see the next section).

![R1 show lldp neighbors and show cdp interface](images/r1-lldp-cdp-interface.png)

### Neighbour table

Guide task 3 asks to fill this from the neighbour commands alone. The R1 rows come from the screenshots above. I took the other rows from the topology and the saved configs. They show what the commands are expected to print: I have no screenshots of those outputs.

| Device | Local port | Neighbour | Neighbour's port | Neighbour's IP | Platform | Seen by |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Gi0/1 | SW1 | Gi0/1 | 10.11.1.2 | cisco 2960 | CDP + LLDP |
| R1 | Gi0/2 | SW2 | Gi0/1 | 10.11.2.2 | cisco 2960 | CDP + LLDP |
| SW1 | Gi0/1 | R1 | Gi0/1 | 10.11.1.1 | Cisco 2911 | CDP + LLDP |
| SW1 | Fa0/24 | SW3 | Fa0/23 | 10.11.1.3 | cisco 2960 | **LLDP only** |
| SW2 | Gi0/1 | R1 | Gi0/2 | 10.11.2.1 | Cisco 2911 | CDP + LLDP |
| SW2 | Gi0/2 | R2 | Gi0/0 | 10.11.2.10 | Cisco 2911 | CDP + LLDP |
| SW3 | Fa0/23 | SW1 | Fa0/24 | 10.11.1.2 | cisco 2960 | **LLDP only** |

PC1 doesn't appear anywhere: end hosts in PT don't speak CDP or LLDP.

## Timers and holdtime (not run, expected result)

Packet Tracer 9.0.1 doesn't have `cdp timer` or `cdp holdtime`. Its help pages list only `cdp run` and `cdp enable`, and the timers are fixed at 60 s and 180 s. On real IOS, guide task 5 would be:

```cisco
cdp timer 30          ! send every 30 s
cdp holdtime 90       ! forget a neighbour after 90 s of silence
```

I didn't time the holdtime experiments, so these are the documented values:

| Experiment | What happens | Worst case |
| --- | --- | --- |
| `no cdp enable` on R1 Gi0/0 | The ISP stops getting updates and counts R1's holdtime down to 0 | 180 s (90 s with the guide's timers) |
| `no cdp run` on SW3 | SW1 keeps SW3 until its last holdtime runs out | 180 s (90 s with the guide's timers) |

Holdtime counts down from the last update received. That's why the screenshot shows 121 and 162 instead of 180.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| PC1 can't ping R2 | R2 has no route back to 10.11.1.0/24 | `ip route 10.11.1.0 255.255.255.0 10.11.2.1` on R2 (fixed during the lab) |
| `show lldp neighbors` is empty | LLDP is off by default | `lldp run` on both ends |
| `cdp timer` / `cdp holdtime` rejected | Not implemented in PT 9.0.1 | Use them on real IOS, or note the defaults |
| `show cdp interfaces` → `% Invalid input` | PT only accepts the singular | `show cdp interface` |
| A device is still in the table after CDP was turned off | Its entry lasts until the holdtime expires | Wait up to 180 s, or `clear cdp table` |

## What I learned

- **CDP and LLDP work at Layer 2.** They see only directly connected devices. They work even with no IP address on the link, and the switch–switch trunk shows that.
- **`detail` is the one with the IP address.** The short version gives name, ports, holdtime, capability and platform.
- **CDP is on by default, LLDP is not.** Turning one off doesn't affect the other. SW3 drops out of CDP but stays visible in LLDP.
- **LLDP splits transmit and receive.** A PC port can keep learning what is attached without telling the user anything about the switch.
- **Both protocols leak** the model, IOS version and addresses. They go off on any port facing an ISP, a customer or an end user.

### Exam-style questions

1. *Which two statements about LLDP are true?* → **It is the IEEE 802.1AB standard** and **transmit and receive can be turned off separately on an interface.** It isn't Cisco-proprietary, it isn't on by default on Cisco devices, and it doesn't run at Layer 3.
2. *Which command shows a neighbour's IP address?* → **`show cdp neighbors detail`.** The short version has no address. `show cdp interface` shows only local timers, and `show cdp traffic` shows only counters.
3. *CDP's default send interval and holdtime?* → **60 / 180.** 30 / 120 are LLDP's defaults.
4. *Where should CDP be turned off for security?* → **On ports facing the internet or a customer.** Trunks, phone ports and EtherChannel members are inside the trusted network. IP phones actually rely on CDP to learn their voice VLAN.

## Next steps

- Take `show cdp neighbors` and `show lldp neighbors` screenshots on SW1, SW2 and SW3 so the whole neighbour table comes from real output.
- Time the holdtime expiry on the ISP after `no cdp enable`.
- Add descriptions to SW2 Gi0/1 · Gi0/2 and SW3 Fa0/23.
- Lab 12: bundle the switch links with EtherChannel.
