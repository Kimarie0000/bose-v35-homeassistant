# Hardware

## Bill of materials

| # | Item | Notes | Approx. cost |
|---|------|-------|--------------|
| 1 | ESP32 development board | Any ESP32 devkit. Tested on ESP32-D0WD-V3, 4 MB flash | €6 |
| 2 | **MAX3232** RS-232 ↔ TTL module | Must be MAX3232, **not** MAX232 | €3 |
| 3 | DB9 male → screw terminal breakout | Only if your MAX3232 board has a DB9 socket | €5 |
| 4 | 3.5 mm stereo (TRS) male → bare wire pigtail | 3-pole. A cut-in-half aux cable works | €4 |
| 5 | Female–female Dupont jumper wires | 4 needed | €2 |
| 6 | 5 V USB power supply + data-capable USB cable | The cable must carry data for the initial flash | €6 |

Total: roughly €25.

### MAX3232, not MAX232

The console's Data Port uses **true RS-232 signalling at ±12 V**, not TTL. The
MAX3232 accepts 3.0–5.5 V on its logic side and can therefore be powered from
the ESP32's 3V3 pin. The older MAX232 needs 5 V and would drive 5 V logic into
the ESP32, which is not 5 V tolerant.

Both chips are sold on visually identical blue boards. Check the marking on the
chip itself before buying.

## The console's Data Port

A 3.5 mm stereo jack on the rear panel, at the same height as the power
connector, labelled **DATA**.

| Contact | Direction | Connects to |
|---------|-----------|-------------|
| Tip     | Console transmits | your RX |
| Ring    | Console receives  | your TX |
| Sleeve  | Ground            | GND |

Serial parameters: **19200 baud, 8 data bits, no parity, 1 stop bit, no flow control.**

The line sits at 0 V when idle — that is normal and not a fault.

## Wiring

```
Bose AV35 console
  3.5 mm DATA port
        |
        |  Tip    (white) -> terminal RXD
        |  Ring   (red)   -> terminal TXD
        |  Sleeve (bare)  -> terminal GND
        v
DB9 male screw-terminal breakout
        |
        |  plugs into
        v
MAX3232 module  (DB9 side = RS-232, header side = 3.3 V TTL)
        |
        |  VCC -> ESP32 3V3     <-- never 5 V
        |  GND -> ESP32 GND
        |  TXD -> ESP32 GPIO17  (silkscreen TX2)
        |  RXD -> ESP32 GPIO16  (silkscreen RX2)
        v
      ESP32  (USB powered, talks to Home Assistant over Wi-Fi)
```

### Notes

* `TXD`/`RXD` appear on **both** sides of the MAX3232 board and mean different
  things. The DB9 side is ±12 V and faces the console; the pin header is 3.3 V
  and faces the ESP32. Never wire the 3.5 mm cable to the header.
* Use `TX2`/`RX2` (GPIO17/16), not `TX0`/`RX0` (GPIO1/3). The latter are wired to
  the USB-serial chip; using them breaks flashing and floods the boot log.
* `VIN` is 5 V and sits at the bottom of the opposite pin column to `3V3`. This
  is the only connection that can damage the board.
* If nothing is received, swap TXD/RXD at the ESP32, then swap terminals 2 and 3
  at the DB9. MAX3232 inputs tolerate ±25 V, so a wrong guess costs nothing.
* Cheap audio pigtails often use **enamelled** strands that look bare but do not
  conduct until the coating is scraped or burnt off.

## Verifying the link

Flash the configuration, power the console on (not standby), and press the
**Query Version** button. The console should answer with an ASCII string:

```
DEF.02.21.00.r13184
UEI DB: 5.3.30.1
Copyright 2019 Bose Corporation
```

That single reply proves the cable, wiring polarity, level shifting, baud rate
and packet framing all at once.
