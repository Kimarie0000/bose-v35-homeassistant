# Serial protocol notes

Bose published an *Installers Guide to the Bose Serial Interface for Bose AV20,
AV35 and AVM Home Theater Control Consoles* (document version 1.01, 9 November
2010). It is not redistributed here. It has been publicly hosted on Remote
Central for years:

<https://files.remotecentral.com/view/7121-18700-1/bose_t_&_v-class_home_theater_systems.html>

The console must be running software **v1.1 or later**. Verified working against
`DEF.02.21.00.r13184` (the final release, May 2019).

## Packet format

```
[length] [status] [opcode_hi] [opcode_lo] [payload...] [checksum]
```

* `length` — total bytes in the packet, including itself and the checksum
* `status` — must be `0x00` in packets sent by the client
* `checksum` — XOR of every preceding byte in the packet
* Leading `0x00` bytes on receive are idle padding and should be skipped

The console answers a command with an optional response packet followed by a
**Ready** packet (`opcode 01 00`). A client must wait for Ready before sending
the next command. A Ready means "accepted", not "completed" — query if you need
to confirm a state change.

An error is signalled by bit `0x40` in the status byte.

## Commands used by this project

| Purpose | Bytes sent | Response |
|---|---|---|
| Query version | `05 00 04 01 00` | ASCII version string |
| Query volume | `07 00 01 15 00 1E 0D` | `05 st 01 15 <V>` where V = 0–100 |
| Set volume | `07 00 01 15 01 <V> <cs>` | Ready only |
| Query zone source | `08 00 01 0A 00 18 18 03` | `08 st 01 0A <Z1> ...` |
| Query room status | `08 00 01 11 00 02 00 1A` | `07 st 01 11 <sp> <M> <RS>`, mute = `M & 1` |
| Enable key-press echo | `07 00 01 1B 01 0D 11` | Ready only |
| Key press | `0A 00 01 04 <key> 01 14 00 00 <cs>` | Ready only |

Volume is **absolute, 0–100** — not step-only.

Power state is derived from the zone source: enumerator `0x00` means the zone is
off. `RmStatus` reports on/off for expansion rooms but **only mute is valid for
the main room**, which is why source is used instead.

## Key codes

| Key | Code |
|---|---|
| Mute (toggle) | `0x01` |
| Volume down | `0x02` |
| Volume up | `0x03` |
| Power ON (assert, not toggle) | `0x8C` |
| Power OFF (assert, not toggle) | `0xCC` |
| TV source | `0x0E` |
| Input 1 / 2 / 3 / 4 / 5 | `0xB3` / `0x12` / `0x13` / `0x15` / `0x52` |
| Front HDMI / Front AV | `0x09` / `0x0A` |
| USB / iPod | `0x08` / `0x07` |
| FM / AM | `0x25` / `0x28` |

`ON_ASSERT` and `OFF_ASSERT` are idempotent, so repeating one is harmless.

## Source enumerators

| Value | Meaning |
|---|---|
| `0x00` | Off |
| `0x04` / `0x05` | FM / AM |
| `0x09`–`0x0D` | Inputs 1–5 |
| `0x0E` | TV |
| `0x0F` / `0x10` | USB / iPod |
| `0x11` | Unify menu |
| `0x12` / `0x13` | Boselink stream 1 / 2 |
| `0x15` / `0x16` | Front HDMI / Front AV |
| `0x17` | System information screen |

The names come from a table whose columns were misaligned in the source PDF, so
a diagnostic `Source raw` sensor exposes the raw hex value for verification.

## Gotchas

* **Key-press notifications reset to disabled whenever the console reboots.**
  The configuration re-enables them on boot.
* The console interleaves internal debug notifications that should be ignored.
* Commands must not be pipelined; this project queues them and gates on Ready,
  with a watchdog so a missed reply cannot wedge the queue.
* In ESPHome, set scripts to `mode: parallel` or `restart`. The default `single`
  silently drops calls made while the script is already running, which quietly
  discards queued commands.
