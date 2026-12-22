# Lab 08 — 802.1Q Trunks, the Native VLAN and DTP

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.1_·_2.2-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

In Lab 07 every VLAN needed its own cable between the switches. Here one 802.1Q trunk carries all of them. Three switches in a row carry VLANs 10, 30 and 99 end to end. The trunks are built the way the exam expects: static, with DTP turned off, an unused native VLAN and only the needed VLANs allowed.

![Topology](topology.svg)

## Objectives

- Know which DTP mode combinations form a trunk, and why two default 2960 ports don't.
- Build static trunks with `switchport nonegotiate`.
- Move the native VLAN off VLAN 1 and limit the allowed VLAN list.
- Reach every switch's management address over the trunks.
- Recognise a native VLAN mismatch, a replaced allowed list and a missing VLAN.

## Files

| File | What it is |
| --- | --- |
| [`trunking-dtp.pkt`](trunking-dtp.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/SW1.cfg`](configs/SW1.cfg) · [`SW2.cfg`](configs/SW2.cfg) · [`SW3.cfg`](configs/SW3.cfg) | Commented commands to rebuild each switch |
| [`configs/*_running-config.txt`](configs/) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## 802.1Q in one paragraph

A trunk adds a 4-byte tag after the source MAC address: a TPID of `0x8100` and a 12-bit VLAN ID, so up to 4094 usable VLANs. Frames in the **native VLAN** cross the trunk *untagged*. Both ends must agree on it. If they don't, untagged frames land in a different VLAN on each side.

## Devices and addressing

| VLAN | Name | Subnet | Members |
| --- | --- | --- | --- |
| 10 | STAFF | 192.168.10.0/24 | PC1 .11 (SW1 Fa0/1), PC3 .13 (SW3 Fa0/1) |
| 30 | GUEST | 192.168.30.0/24 | PC2 .12 (SW1 Fa0/2), PC4 .14 (SW3 Fa0/2) |
| 99 | MGMT | 192.168.99.0/24 | SW1 .11, SW2 .12, SW3 .13 (Vlan99 SVI) |
| 999 | NATIVE | — | Native VLAN of the trunks. No port is assigned to it |

| From | To | Cable | Role |
| --- | --- | --- | --- |
| SW1 Fa0/24 | SW2 Fa0/24 | Crossover | Trunk |
| SW2 Gi0/1 | SW3 Gi0/1 | Crossover | Trunk |
| SW1 Fa0/1 · Fa0/2 | PC1 · PC2 | Straight-through | Access |
| SW3 Fa0/1 · Fa0/2 | PC3 · PC4 | Straight-through | Access |

The switches are Catalyst 2960-24TTs. SW2 has no hosts, it only passes the VLANs through, so it needs all of them in its VLAN database anyway. Every unused port is shut down.

## DTP: which combinations form a trunk

The guide asks for this table to be filled in by testing each pair on SW2 Gi0/1 ↔ SW3 Gi0/1. I didn't run these tests, so the table below shows Cisco's documented DTP behaviour, not observed output.

| SW2 | SW3 | Operational mode (SW2 / SW3) | Trunk? |
| --- | --- | --- | --- |
| dynamic auto | dynamic auto | access / access | ✘ Both only answer, neither asks |
| dynamic auto | dynamic desirable | trunk / trunk | ✔ |
| dynamic desirable | dynamic desirable | trunk / trunk | ✔ |
| trunk | dynamic auto | trunk / trunk | ✔ |
| trunk | access | trunk / access | ✘ Mismatch: one end tags, the other doesn't |
| trunk + nonegotiate | dynamic desirable | trunk / access | ✘ SW2 sends no DTP, so SW3 never hears a trunk request |

The rule: one side has to **ask** (`desirable` or `trunk`), and the other has to **answer** DTP (`auto`, `desirable` or `trunk`). `nonegotiate` stops a port from sending DTP, so only a static trunk on the other end will work with it.

**Before any trunk config** (guide task 2): a 2960 port defaults to `dynamic auto`. Two `auto` ports never form a trunk, so Fa0/24 comes up as an access port in VLAN 1. PC1 → PC3 fails, because VLAN 10 isn't carried between the switches.

## Configuration

Every inter-switch port (SW1 Fa0/24, SW2 Fa0/24 and Gi0/1, SW3 Gi0/1):

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,30,99
```

| Command | Why |
| --- | --- |
| `switchport mode trunk` | Always a trunk, whatever the other side says |
| `switchport nonegotiate` | No DTP frames. A device plugged in here can't negotiate its own trunk |
| `native vlan 999` | Untagged traffic goes to a VLAN no host is in, not VLAN 1 |
| `allowed vlan 10,30,99` | Only the VLANs that need to cross. Everything else stays local |

Per-switch commands, including the access ports and the management SVI, are in [`configs/`](configs/).

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | SW2 | `show interfaces trunk` | Both trunks: mode `on`, 802.1q, native 999, VLANs 10,30,99 in all three sections |
| 2 | SW1 | `ping 192.168.99.13` | ✔ to SW3 across two trunks |
| 3 | PC1 | `ping 192.168.10.13` | ✔ to PC3 |
| 4 | PC2 | `ping 192.168.30.14` | ✔ to PC4 |

### Results

**SW2 trunks, final state.** Mode `on` means a static trunk. The three lower sections are: VLANs allowed → allowed *and* existing on this switch → allowed, existing *and* forwarding in STP.

![SW2 show interfaces trunk](images/sw2-trunk.png)

## Faults

### Native VLAN mismatch (tested)

Setting SW3 Gi0/1 back to native VLAN 1 produced this console message within a minute:

![CDP native VLAN mismatch message](images/native-vlan-mismatch.png)

**CDP** noticed it: each switch advertises its native VLAN in CDP, so the two ends can compare. The trunk stays up, which makes the problem easy to miss. Untagged frames sent from VLAN 999 on SW2 arrive in VLAN 1 on SW3. Fixed with `switchport trunk native vlan 999` on SW3 Gi0/1.

### Replacing the allowed list (not run, expected result)

`switchport trunk allowed vlan 10` on SW1 Fa0/24 **replaces** the list instead of adding to it.

- PC2 → PC4 (VLAN 30) and SW1's management pings (VLAN 99) stop working. PC1 → PC3 keeps working.
- In `show interfaces trunk`, SW1 Fa0/24 shows only VLAN 10 in all three sections.
- Fix: `switchport trunk allowed vlan add 30,99`. Typing the full list again, `allowed vlan 10,30,99`, also works.

### Deleting VLAN 30 on SW2 (not run, expected result)

- VLAN 30 stays in the first section (*allowed on trunk*), since the allowed list didn't change.
- It disappears from the second (*allowed and active*) and third (*forwarding*) sections, because SW2 no longer has the VLAN.
- PC2 → PC4 breaks: SW2 is in the middle and drops frames for a VLAN it doesn't know. A trunk only carries a VLAN through a switch that has it.
- `vlan 30` / `name GUEST` brings it back.

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Two switches connected with default settings don't pass any VLAN but 1 | Both ports are `dynamic auto` | Static trunk on both sides |
| `%CDP-4-NATIVE_VLAN_MISMATCH` | Different native VLANs on the two ends | Same native VLAN on both ends |
| One VLAN stopped crossing after a trunk change | `allowed vlan X` without `add` replaced the list | `allowed vlan add` |
| VLAN listed as allowed but missing from the "active" section | The VLAN doesn't exist on this switch | Create the VLAN, also on switches that only pass it through |

## What I learned

- **Two defaults don't make a trunk.** `dynamic auto` only answers, so two of them stay access ports.
- **Static trunk + `nonegotiate`** is the safe form: nothing to negotiate, nothing for an attacker's device to negotiate with.
- **The native VLAN is untagged,** and both ends must agree. CDP is what reports a mismatch.
- **`allowed vlan` replaces, `allowed vlan add` adds.** One missing word removes every other VLAN from the trunk.
- **Read `show interfaces trunk` section by section.** A VLAN that is allowed but missing from the second section doesn't exist on that switch.

### Exam-style questions

1. *Two 2960 switches are connected and both ports are left at default. What happens?* → **The link stays access.** Both are `dynamic auto`.
2. *Which is true about the native VLAN on a trunk?* → **Native VLAN frames are sent untagged.** It doesn't have to be VLAN 1, and DTP doesn't set it.
3. *The allowed list is 10,20,30. What does `switchport trunk allowed vlan 40` leave?* → **Only 40.** The command replaces the list.
4. *One port is `dynamic desirable`, the other `access`. Result?* → **Access.** An access port never becomes a trunk.
5. *Size of the 802.1Q tag and of its VLAN ID field?* → **4 bytes, 12 bits.**

## Next steps

- Run the DTP combinations and the two remaining faults in PT and add the output.
- Park the unused ports in a dead VLAN with `switchport mode access`. Now they sit in VLAN 1 at `dynamic auto`, though shut down.
- Lab 09: route between VLAN 10 and 30 with router-on-a-stick over a trunk.
