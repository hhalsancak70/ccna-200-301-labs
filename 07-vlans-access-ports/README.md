# Lab 07 — VLANs, Access Ports and a Voice VLAN

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.1-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

Two switches share three VLANs: staff, guest and voice. Trunks come in the next lab, so here every VLAN that crosses between the switches gets **its own cable**. That works, but it doesn't scale, and seeing why is the point of the lab. An IP phone and a PC share one switch port, with the phone's traffic in a separate voice VLAN.

![Topology](topology.svg)

## Objectives

- Create named VLANs on two switches and assign access ports.
- Put a phone and a PC on one port with a data VLAN and a voice VLAN.
- Park every unused port in a dead VLAN and shut it down.
- Give both switches a management SVI, then explain why the two can't reach each other.
- Know what happens to a port when its VLAN is deleted, and where the VLAN database lives.

## Files

| File | What it is |
| --- | --- |
| [`vlans-access-ports.pkt`](vlans-access-ports.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) | Commented commands to rebuild each switch |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## VLAN plan

| VLAN | Name | Subnet | Used for |
| --- | --- | --- | --- |
| 10 | STAFF | 192.168.10.0/24 | Staff PCs |
| 30 | GUEST | 192.168.30.0/24 | Guest PCs |
| 50 | VOICE | — | IP phone traffic. The phone gets no IP address in this lab |
| 99 | MGMT | 192.168.99.0/24 | Switch management: SW1 .11, SW2 .12 |
| 999 | PARKING | — | Unused ports. No device should ever be in it |

## Ports and addressing

| Switch | Port | Connected to | VLAN |
| --- | --- | --- | --- |
| SW1 | Fa0/1 | PC-S1, 192.168.10.11 | 10 |
| SW1 | Fa0/2 | PHONE1 → PC-S2, 192.168.10.12 | data 10, voice 50 |
| SW1 | Fa0/3 | PC-G1, 192.168.30.11 | 30 |
| SW2 | Fa0/1 | PC-S3, 192.168.10.13 | 10 |
| SW2 | Fa0/2 | PC-G2, 192.168.30.12 | 30 |
| SW1 ↔ SW2 | Fa0/23 | Crossover | 10 |
| SW1 ↔ SW2 | Fa0/24 | Crossover | 30 |
| Both | All other ports (Fa0/4–22 or Fa0/3–22, Gi0/1–2) | — | 999, shut down |

The switches are Catalyst 2960-24TTs and the phone is a Cisco 7960 with its power adapter. PC-S2 plugs into the phone's PC port, so it reaches the switch through the phone. All PCs use /24 masks. Their gateway is set to .1, but there's no router yet, so only same-VLAN traffic is expected to work.

## Configuration

```cisco
! Both switches
vlan 10
 name STAFF
vlan 30
 name GUEST
vlan 50
 name VOICE
vlan 99
 name MGMT
vlan 999
 name PARKING

! SW1 Fa0/2: the phone and the PC behind it
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 50

! The link that carries VLAN 30 between the switches
interface FastEthernet0/24
 switchport mode access
 switchport access vlan 30

! Unused ports
interface range FastEthernet0/4 - 22 , GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 999
 shutdown

interface Vlan99
 ip address 192.168.99.11 255.255.255.0
```

`switchport mode access` turns off trunk negotiation (DTP), so the port can only ever be an access port. The full commands, port by port, are in [`configs/`](configs/).

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | SW1, SW2 | `show vlan brief` | Five named VLANs, ports in the right VLANs, unused ports in 999 |
| 2 | SW1 | `show interfaces fa0/2 switchport` | Access Mode VLAN 10 (STAFF), Voice VLAN 50 |
| 3 | PC-S1 | `ping 192.168.10.13` (PC-S3, other switch) | ✔ through Fa0/23 |
| 4 | PC-G1 | `ping 192.168.30.12` (PC-G2, other switch) | ✔ through Fa0/24 |
| 5 | PC-S1 | `ping 192.168.30.11` (PC-G1) | ✘ different VLAN, no router |
| 6 | SW1 | `ping 192.168.99.12` | ✘ see below |

### Results

**SW1.** VLAN 10 has Fa0/23 and VLAN 30 has Fa0/24: one cable per VLAN to SW2. Fa0/2 is listed under VLAN 10 *and* VLAN 50, because a voice VLAN port belongs to both.

![SW1 show vlan brief](images/sw1-vlan-brief.png)

**SW2.** VLAN 50 is empty because no phone is connected here. VLAN 99 is empty on both switches, which matters below.

![SW2 show vlan brief](images/sw2-vlan-brief.png)

**SW1 Fa0/2.** The port is still a *static access* port. The voice VLAN doesn't make it a trunk:

![SW1 show interfaces fa0/2 switchport](images/sw1-fa0-2-switchport.png)

The phone learned VLAN 50 from the switch through CDP. The PT phone lists VLAN 50 in its own VLAN table, which shows it.

### Why the switches can't ping each other's management address

An SVI is only up when at least one port in its VLAN is up. No port on either switch is in VLAN 99: Fa0/23 carries only VLAN 10 and Fa0/24 only VLAN 30. So `interface Vlan99` stays down on both switches, and even if it came up, nothing would carry VLAN 99 frames from one switch to the other.

A third cable, with both ends in VLAN 99, would fix it. That is the problem with this design: **every new VLAN needs another cable and two more ports.** With ten VLANs that's ten cables. A trunk carries all of them over one link by tagging each frame with its VLAN (802.1Q). That's Lab 08.

### Experiments

I didn't run the two experiments in this lab, so there are no screenshots for them. This is what IOS documents and what the exam expects:

**Deleting VLAN 30 on SW2** (`no vlan 30`):

- Fa0/2 (PC-G2) and Fa0/24 drop out of `show vlan brief`. They aren't moved to VLAN 1.
- `show interfaces fa0/2 switchport` still says `Access Mode VLAN: 30 (Inactive)`. The port keeps its configuration but forwards nothing, so PC-G2 loses contact with PC-G1.
- `vlan 30` brings the ports straight back, because their configuration never changed.

**`erase startup-config` and `reload` on SW1:**

- VLANs are stored in **`vlan.dat` in flash**, not in the startup-config, so all five VLANs survive.
- The port assignments are in the startup-config, so they are lost. After the reload every port is back in VLAN 1.
- A full reset needs `delete flash:vlan.dat` as well.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `interface Vlan99` stays down even with `no shutdown` | No active port in VLAN 99 | Expected in this lab. Solved with a trunk in Lab 08 |
| The phone doesn't boot | The PT IP Phone 7960 has no power until its adapter is connected | Physical tab → drag the power adapter onto the phone |
| A port in VLAN 999 is used for a new device | Parked ports are shut down on purpose | Move it to the right VLAN first, then `no shutdown` |

## What I learned

- **A VLAN is a separate broadcast domain.** PC-S1 and PC-G1 are on the same switch but can't talk without a router.
- **Without a trunk, each VLAN needs its own link,** and VLAN 99 has none. That is why the management addresses can't reach each other.
- **A voice VLAN port is still an access port:** the phone tags its own traffic with VLAN 50, and the PC's traffic goes untagged into VLAN 10.
- **Parking unused ports** in a dead VLAN and shutting them down means a cable plugged in at random doesn't land in a real VLAN.
- **VLANs live in `vlan.dat`,** port assignments in the running-config. They are saved and erased separately.

### Exam-style questions

1. *What happens to an access port when its VLAN is deleted?* → **The port goes inactive and forwards no traffic.** It is not moved to VLAN 1.
2. *Which VLANs can't be deleted? (choose 2)* → **1 and 1002.** VLAN 1 and VLANs 1002–1005 are permanent. 99, 1006 and 4094 can be deleted.
3. *An IP phone and the PC behind it share a switch port. Which is true?* → **The phone's traffic is tagged with the voice VLAN; the PC's is untagged.** The port doesn't have to be a trunk.
4. *Where does a 2960 keep its VLAN database?* → **In flash, in `vlan.dat`.**

## Next steps

- Lab 08: replace Fa0/23 and Fa0/24 with one 802.1Q trunk and bring VLAN 99 across.
- Run the two experiments above and add the screenshots.
