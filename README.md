# TinyBench

**The TinyBench power supply: a pocket Wi-Fi USB-C bench supply.**

A gum-pack-sized bench power supply that runs from any USB-C PD charger and is controlled from your phone.
Plug a charger into the back, take power from the XT30 on the front, and set voltage, current limit and output
on/off from a web page. Live volts, amps, watts and board temperature update several times a second.

![The TinyBench power supply: a small black case with TinyBench on the lid and an XT30 output](docs/images/tinybench_hero.jpg)

![Exploded view: lid, PicoPD Pro with the ESP32-C3 stacked underneath, XT30 output, and the base](docs/images/tinybench_exploded.jpg)

It's built from two off-the-shelf boards and a 3D-printed case, with no custom PCB:

- a **CentyLab PicoPD Pro** (AP33772S USB PD 3.1 sink, up to 5 A and 28 V on EPR chargers), or the larger
  **CentyLab RotoPD Pro** (240 W, up to 48 V; enclosure ready, firmware support planned)
- an **ESP32-C3 Super Mini Plus** stacked underneath as the brain, talking to the power chip over I2C

> This project is independent and not affiliated with or endorsed by CentyLab.

## Features

- Phone web page: pick a charger profile, set voltage and current limit, switch the output, see live readings
- Works with fixed-voltage chargers (5/9/15/20 V steps), PPS chargers (adjustable voltage, real current limit)
  and PD 3.1 AVS chargers (adjustable 15 to 28 V)
- Output always boots **off**; firmware over-current trip (about 60 ms) plus the chip's own OCP, 80 °C trip,
  hardware watchdog
- Three ways to join Wi-Fi, no recompiling: the Home Assistant app over Bluetooth (Improv), USB right after
  flashing, or the setup page on its own hotspot
- Home Assistant integration over MQTT: output switch, voltage, current limit and live readings as entities
- Web page, JSON API and over-the-air firmware updates (with automatic rollback); no login by default, optional
  device password as a build option
- RGB status LED (colour + blink code), visible through a light pipe
- Optional 0.91" OLED lid (in progress)

## Status

Working prototype (PicoPD Pro version), not yet v1.

| Feature | Tested on hardware? |
|---|---|
| Power-chip control, live readings, fixed-voltage charger profiles, output switch | ✅ (v0.1.4) |
| Over-the-air updates | ✅ (v0.1.1) |
| Web page with no login, setup page, joining Wi-Fi from the setup page | ✅ (v0.2.1) |
| Bluetooth (Improv) Wi-Fi setup | ⚠️ **not yet tested** |
| Home Assistant over MQTT | ⚠️ **not yet tested** |
| Output under a real load (current reading, trips), 28 V EPR | ⚠️ not yet tested |
| Browser flasher, Improv over USB | ⚠️ not yet tested |

Also read the known limitations in [docs/safety.md](docs/safety.md#known-limitations).

## Choose your build

Pick one variant and use its name everywhere: the firmware preset, the case files and the guides.

| Variant | Board | OLED | Rotary encoder | Firmware | Case |
|---|---|---|---|---|---|
| `picopd` | PicoPD Pro | | | ✅ | ✅ |
| `picopd-oled` | PicoPD Pro | ✅ | | ✅ (display output coming soon) | ✅ |
| `picopd-encoder` | PicoPD Pro | | ✅ | coming soon | coming soon |
| `picopd-oled-encoder` | PicoPD Pro | ✅ | ✅ | coming soon | coming soon |
| `rotopd` | RotoPD Pro | | | coming soon | ✅ |
| `rotopd-oled` | RotoPD Pro | ✅ | | coming soon | ✅ |
| `rotopd-encoder` | RotoPD Pro | | ✅ | coming soon | coming soon |
| `rotopd-oled-encoder` | RotoPD Pro | ✅ | ✅ | coming soon | coming soon |

**No tools?** Flash a prebuilt `picopd` or `picopd-oled` firmware from Chrome or Edge with the
[browser flasher](https://apond308.github.io/tinybench/). It can also send your Wi-Fi details right after flashing.

Or build the firmware for a variant yourself (ESP-IDF v6.0), from the `firmware/` folder:

```
cd firmware
idf.py --preset picopd-oled build
idf.py --preset picopd-oled -p <PORT> flash
```

Plain `idf.py build` builds `picopd`. A "coming soon" variant stops the build with a message saying so. The
presets live in `CMakePresets.json`, each variant's settings in `variants/<name>.defaults`, and
`idf.py menuconfig` → *Supply build variant* shows the same switches.

## Build it

1. [Parts list](docs/bom.md)
2. [Print the case](docs/printing.md)
3. [Flash the firmware](docs/flashing.md) (do this **before** wiring and closing the case)
4. [Wire and assemble](docs/assembly.md), using the [wiring table](docs/wiring.md)
5. [Set it up and use it](docs/using.md)

Read [safety](docs/safety.md) first. Stuck? See [troubleshooting](docs/troubleshooting.md).

## Repository layout

```
firmware/                 ESP32-C3 firmware (ESP-IDF v6.0): main/, CMakePresets.json, sdkconfig.defaults
firmware/variants/        per-variant firmware settings, selected by CMakePresets.json
firmware/rp2040-sleep/    tiny firmware that parks the PicoPD's own RP2040 so the ESP32 can own the power chip
hardware/                 OpenSCAD enclosures for both boards + make_stls.sh
docs/                     build and user guides
flasher/                  browser flasher page (ESP Web Tools), built and published by GitHub Actions
```

## License

- Firmware (`firmware/`, `flasher/`, build files): [MIT](LICENSE)
- Enclosures (`hardware/`) and documentation (`docs/`): [CC BY-SA 4.0](hardware/LICENSE.md)

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for what this builds on.
