# Bose Lifestyle V35 → Home Assistant

Control and **monitor** a Bose Lifestyle V25/V35 (AV20/AV35/AVM console) from
Home Assistant over its rear RS-232 Data Port, using an ESP32 and a MAX3232
level shifter running ESPHome.

Entirely local. No cloud, no network interface on the console, no vendor support
required.

## Why

The Lifestyle V35 predates SoundTouch and has **no network interface at all**: no
Ethernet, no Wi-Fi. Home Assistant's Bose integrations cannot see it, and IR
control is one-way with no idea of the system's actual state.

The console does, however, expose a documented RS-232 control interface that
Bose shipped for professional installers. That interface is bidirectional: it
reports volume, power, mute and source, and pushes a notification whenever
somebody presses a button on the physical remote.

## What you get

**Controls**

* Power on / off (discrete asserts, not a toggle)
* Volume slider, absolute 0–100
* Volume up / down, mute
* Source selection

**Live state**

* Volume level as reported by the console
* Power state
* Mute state
* Current source, plus a raw diagnostic value

**Tracks the physical remote.** Key-press notifications are enabled, so pressing
a button on the Bose remote triggers an immediate re-read instead of leaving
Home Assistant out of date.

## Hardware

Roughly **€25** of parts. See [docs/hardware.md](docs/hardware.md) for the full
bill of materials, wiring diagram and gotchas.

| Item | Note |
|------|------|
| ESP32 devkit | any board |
| MAX3232 module | **not** MAX232; the port is true ±12 V RS-232 |
| DB9 → screw terminal breakout | if your MAX3232 board has a DB9 socket |
| 3.5 mm stereo (TRS) → bare wire pigtail | 3-pole |
| 4 × female–female jumpers, USB PSU | |

```
Console DATA jack  ->  MAX3232  ->  ESP32  ->  Wi-Fi  ->  Home Assistant
     3.5 mm TRS         ±12 V        3.3 V
     19200 8N1
```

## Installation

1. Wire it up per [docs/hardware.md](docs/hardware.md).
2. Copy `esphome/secrets.yaml.example` to `secrets.yaml` and fill it in.
3. Flash `esphome/bose-remote.yaml` over USB once. Everything after that is OTA.
4. Add the device in Home Assistant. It is auto-discovered.
5. Power the console **on** (not standby) and press **Query Version**. A reply
   like `DEF.02.21.00.r13184` confirms the whole chain works.

### Optional: one media player entity

`homeassistant/media_player.yaml` wraps the individual entities into a single
`media_player.bose_v35` card with power, volume slider, mute and a source
dropdown. Paste it into `configuration.yaml` and restart.

## Compatibility

Should work with any console covered by Bose's installer guide:

* Lifestyle V25 / V35
* Lifestyle 135 / 235 / 525 / 535 (and Series II / III / SoundTouch variants)
* Lifestyle T10 / T20, 510 / 520
* VideoWave

Developed and tested against a **Lifestyle V35** with an AV35 console running
software `02.21.00`. The console must be on **v1.1 or later**.

## Protocol

See [docs/protocol.md](docs/protocol.md) for packet format, checksum, the
commands used, key codes and source enumerators.

Highlights:

* 19200 8N1, packets are `[len][status][opcode×2][payload][XOR checksum]`
* Volume is absolute 0–100, not step-only
* Power state is derived from the source enumerator, because `RmStatus` reports
  on/off only for expansion rooms, not the main room
* Key-press notifications reset to disabled on every console reboot

## Credits

Packet framing and the queue-and-Ready approach build on
[eventai/ESPHome_Bose_ESP32-RS232](https://github.com/eventai/ESPHome_Bose_ESP32-RS232),
which implements command sending for the same consoles. This project adds the
state-reporting half: volume, power, mute and source read back from the
console, plus Home Assistant entities for them.

Protocol reference: *Installers Guide to the Bose Serial Interface for Bose AV20,
AV35 and AVM Home Theater Control Consoles*, v1.01, Bose Corporation, 2010. Not
redistributed here; it has been publicly available on
[Remote Central](https://files.remotecentral.com/view/7121-18700-1/bose_t_&_v-class_home_theater_systems.html).

## Licence

GPL-3.0, matching the upstream project this derives from. See [LICENSE](LICENSE).
