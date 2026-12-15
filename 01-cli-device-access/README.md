# Lab 01 — CLI Basics and Secure Device Access

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0-1BA0D7?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA_200--301-2.8_·_5.3_·_5.4-005073)
![Status](https://img.shields.io/badge/status-working-2ea44f)

A router and a switch straight out of the box. I configured R1 from a laptop over the console cable, locked down both devices with local passwords, and then managed them over the network with Telnet. The lab also shows where the configuration lives and what happens when you reload without saving.

![Topology](topology.svg)

## Objectives

- Work in the IOS CLI over a console connection (Laptop-PT Terminal → R1).
- Protect privileged EXEC with `enable secret` and see how it relates to `enable password`.
- Secure the console and **all** VTY lines, with a 10-minute timeout and `logging synchronous` on the console.
- Encrypt plain-text passwords and enforce a minimum length of 10 characters.
- Give both devices a MOTD banner and an IP address, and make the switch manageable from other subnets.
- Prove that running-config lives in RAM and startup-config in NVRAM.

## Files

| File | What it is |
| --- | --- |
| [`cli-device-access.pkt`](cli-device-access.pkt) | The Packet Tracer lab (opens in PT 9.0+) |
| [`configs/R1.cfg`](configs/R1.cfg) · [`configs/SW1.cfg`](configs/SW1.cfg) | Commented commands to rebuild each device from scratch |
| [`configs/R1_running-config.txt`](configs/R1_running-config.txt) · [`configs/SW1_running-config.txt`](configs/SW1_running-config.txt) | `show running-config` exported from the lab |
| [`topology.svg`](topology.svg) | Topology diagram |
| [`images/`](images/) | Verification screenshots |

## Devices and addressing

| Device | Model | Interface | Address | Gateway |
| --- | --- | --- | --- | --- |
| R1 | Cisco 2911 | Gi0/0 | 192.168.1.1/24 | — |
| SW1 | Catalyst 2960-24TT | Vlan1 | 192.168.1.2/24 | 192.168.1.1 |
| PC1 | PC-PT | Fa0 | 192.168.1.10/24 | 192.168.1.1 |
| ADMIN | Laptop-PT | RS-232 | — (console only) | — |

## Cabling

| From | To | Cable |
| --- | --- | --- |
| PC1 Fa0 | SW1 Fa0/1 | Copper straight-through |
| SW1 Gi0/1 | R1 Gi0/0 | Copper straight-through |
| ADMIN RS-232 | R1 Console | Console (rollover) |

## Configuration

Full, commented scripts: [`configs/R1.cfg`](configs/R1.cfg) and [`configs/SW1.cfg`](configs/SW1.cfg). The security part is the same on both devices:

```cisco
no ip domain-lookup
security passwords min-length 10
enable secret Ccna01!Secret
service password-encryption
!
line con 0
 password Con01!Pass
 login
 exec-timeout 10 0
 logging synchronous
line vty 0 15
 password Vty01!Pass
 login
 transport input telnet
!
banner motd #Sadece yetkili personel. Tum erisimler kayit altindadir.#
```

The switch is managed through its SVI. `ip default-gateway` is what lets it answer hosts in other subnets, because a 2960 without `ip routing` doesn't route for itself:

```cisco
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
ip default-gateway 192.168.1.1
```

Passwords here are the lab's practice values, not real credentials.

## Verification

| # | Where | Command | Expected result |
| --- | --- | --- | --- |
| 1 | R1 | `show running-config` | `enable secret 5 …`, console/VTY passwords as `password 7 …`, MOTD banner, `transport input telnet` on vty 0–15 |
| 2 | PC1 | `telnet 192.168.1.1` → `show users` | MOTD shown, VTY password then enable secret accepted; session listed on vty 0 from 192.168.1.10 |
| 3 | PC1 | `telnet 192.168.1.2` | Same login flow on SW1 |
| 4 | R1 | `show version` / `show flash:` | IOS 15.1(4)M4, config register 0x2102, image `c2900-universalk9-mz.SPA.151-4.M4.bin` |
| 5 | R1 | `show startup-config` before and after `copy running-config startup-config` | "startup-config is not present" before the first save, full config after |

### Results

**Running configuration.** Console and VTY passwords are stored as type 7 because `service password-encryption` is on. The MOTD banner is in place, and both VTY ranges (0–4 and 5–15) accept Telnet only.

![R1 running-config](images/r1-running-config.png)

**Remote access.** From PC1 I opened a Telnet session to R1 and ran `show users`: the console session sits idle on `con 0`, and my own session (marked `*`) is on `vty 0`, coming from 192.168.1.10.

![Telnet and show users](images/telnet-show-users.png)

**Version and flash.** Config register `0x2102` means a normal boot: IOS from flash, configuration from NVRAM. The only IOS image in flash is `c2900-universalk9-mz.SPA.151-4.M4.bin`, which is release 15.1(4)M4.

![show version and show flash](images/show-version-flash.png)

## Troubleshooting notes

| Symptom | Cause | Fix |
| --- | --- | --- |
| A mistyped command freezes the CLI for a while with `Translating "…"…domain server` (found during review of this lab) | IOS treats an unknown word as a hostname and tries DNS | `no ip domain-lookup` |
| An extra banner with only "Sadec" appeared after the MOTD (found during review) | A `banner login c …` line was started by mistake; `c` became the delimiter, so the text ended at the next "c" | `no banner login` |
| The Turkish "ü" in "Tüm" vanished from the banner | Packet Tracer's CLI only accepts ASCII | Write "Tum" |
| `exec-timeout 10 0` doesn't appear in `show running-config` | 10 minutes is already the IOS default, and defaults aren't printed | Nothing to fix. A non-default value such as `exec-timeout 5 0` would be printed |
| Telnet from PC1 says `Password required, but none set` | `login` on the VTY lines but no `password` | Add `password …` under `line vty 0 15` |

## What I learned

- **How many VTY lines?** `show line` on R1 lists 16 VTY lines, vty 0 to 15. If I had only configured `line vty 0 4`, the sixth session onwards would land on lines 5–15. Those lines would have no password and no `transport input` rule of mine, so they'd either refuse logins or follow different rules from 0–4. Configuring `line vty 0 15` gives every session the same rules. IOS still shows them as two blocks, 0–4 and 5–15.
- **Where the config lives.** Before my first save, `show startup-config` only said "startup-config is not present": NVRAM was empty. After `copy running-config startup-config` it showed the whole configuration. Then I changed the hostname to `DENEME` and reloaded without saving. The router came back as `R1`. The running-config is in RAM and is lost at reload; at boot, IOS copies startup-config from NVRAM into RAM, and the last saved hostname was R1.
- **enable password vs. enable secret.** With both configured, only the secret worked. IOS ignores `enable password` whenever `enable secret` exists. In `show running-config` the secret appeared as `enable secret 5 …` (an MD5 hash) and the password as `enable password 7 …`, only because `service password-encryption` was on. Type 7 is a reversible encoding: anyone with the config can turn it back into the password in seconds. So I removed the `enable password` and saved again.
- **service password-encryption is not real security.** It only stops someone reading a password over my shoulder. The real protection is the one-way hash of `enable secret`, and later SSH instead of Telnet, because Telnet sends everything, passwords included, in clear text.
- **show version.** R1 runs IOS 15.1(4)M4 from `c2900-universalk9-mz.SPA.151-4.M4.bin`. The config register is `0x2102`, a normal boot. `0x2142` would skip startup-config, which is the password-recovery trick.
- **Managing a switch from another subnet** needs two things: an IP address on an SVI, and `ip default-gateway`. Without the gateway, SW1 can reply only to hosts in 192.168.1.0/24.

### Exam-style questions

1. *Both `enable password` and `enable secret` are set. Which one is asked for after `enable`?* → **enable secret**. When both exist, the secret always wins.
2. *Which statement about `service password-encryption` is true?* → **It uses type 7, which is easily reversed.** It doesn't hash anything with MD5, and it doesn't touch `enable secret`.
3. *Which two settings make a 2960 manageable from another subnet?* → **An IP address on an SVI** and **`ip default-gateway`**.
4. *Why are unsaved changes lost after `reload`?* → **Running-config is held in RAM; startup-config is in NVRAM.**

## Next steps

- SW1's saved configuration has no `security passwords min-length 10` (R1 has it). Re-enter it on SW1 and check that a short password is refused.
- The R1 running-config screenshot shows only the lower half of the config (lines, banner); the `enable secret` and `security passwords` lines aren't in it. The version screenshot doesn't show the IOS version and uptime lines. Both can be retaken.
- Lab 30 replaces Telnet with SSH v2, local usernames and `access-class` on the VTY lines.
