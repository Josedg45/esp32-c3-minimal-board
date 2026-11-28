# ESP32-C3 Minimal Board

A minimal development board for the **ESP32-C3-MINI-1** module, designed in **KiCad 10**. It is a 2-layer, 32 × 30 mm board with USB-C power and programming, ESD protection, a 3.3 V LDO, reset/boot buttons, a status LED, and pin headers.

I built this as my first complete PCB design, from schematic to manufacturing files. My goal was to understand *why* each part of a microcontroller board is there, not just to copy a reference design.

| 3D render | Layout |
|---|---|
| ![3D render](docs/images/render_top.png) | ![PCB layout](docs/images/layout.png) |

![Schematic](docs/images/schematic.png)

Full schematic: [docs/schematic.pdf](docs/schematic.pdf)

**Status:** design complete. ERC clean (0 errors, 0 warnings, see [docs/erc-report.rpt](docs/erc-report.rpt)) and DRC clean with PCBWay rules (0 violations, 0 unconnected pads, see [docs/drc-report.rpt](docs/drc-report.rpt)). Not fabricated yet.

## Specs

| | |
|---|---|
| MCU | ESP32-C3-MINI-1 (RISC-V, Wi-Fi 2.4 GHz, BLE 5) |
| Input | USB-C, 5 V (USB 2.0 Full Speed, native USB on the chip) |
| Regulator | AP2112K-3.3 LDO, 600 mA |
| Protection | USBLC6 ESD array on D+, D− and VBUS |
| Board | 2 layers, 1.6 mm FR4, 32 × 30 mm |
| Passives | 0603 |
| Fab rules | PCBWay standard capabilities |
| I/O | UART header (3V3, GND, TX, RX) and GPIO3–GPIO7 header |

## Block diagram

```
USB-C ──► USBLC6 (ESD) ──► 22 Ω series ──► ESP32-C3 USB (GPIO18/19)
  │
  └─ VBUS 5 V ──► AP2112K-3.3 LDO ──► 3V3 ──► ESP32-C3-MINI-1
                                         ├─► Reset (EN) and Boot (GPIO9) buttons
                                         ├─► Strapping pull-ups (GPIO2, GPIO8, GPIO9)
                                         └─► LED (GPIO10), UART and GPIO headers
```

## Key design decisions

These are the decisions I made and why. The full reasoning, with the numbers, is in [docs/design-notes.md](docs/design-notes.md).

1. **No USB-to-serial chip.** The ESP32-C3 has a full-speed USB PHY built in. D+/D− go straight to GPIO19/GPIO18. That removes a CH340/CP2102, a crystal and some passives.
2. **One 5.1 kΩ pull-down per CC pin.** Without Rd on CC1/CC2, a USB-C charger never turns on VBUS. They have to be separate resistors: sharing one resistor between both CC pins is the bug that made the first Raspberry Pi 4 fail with e-marked cables.
3. **ESD protection next to the connector.** The USBLC6 sits right behind J1, so a discharge gets clamped before it travels across the board. I picked it for its low capacitance, which doesn't round off the edges of the USB data signals.
4. **22 Ω series resistors next to the chip.** They act as source termination on D+/D−, following Espressif's hardware design guidelines.
5. **AP2112K-3.3 LDO.** Worst case VBUS is 4.40 V and the max dropout is 0.4 V at 600 mA, which leaves about 0.7 V of headroom over 3.3 V. It can supply the ~340 mA Wi-Fi TX peak and meets Espressif's ≥ 500 mA recommendation.
6. **Strapping pins defined at boot.** GPIO2, GPIO8 and GPIO9 have 10 kΩ pull-ups. GPIO9 also has the BOOT button to GND. EN has a 10 kΩ / 1 µF RC network for a clean power-on reset.
7. **Antenna outside the board.** The module's antenna hangs over the board edge, so there is no copper, via or component under it.

## Layout

- **Placement by pin location.** Each part sits on the same side of the module as the pin it connects to: decoupling and EN on the left, USB on the right, GPIOs at the bottom. This kept most nets short and avoided crossings.
- **Straight USB channel.** J1 → USBLC6 → 22 Ω → module, in a straight vertical line, routed as a differential pair on the top layer.
- **Decoupling at the pins.** The 100 nF and 10 µF capacitors sit at the module's 3V3 pin, with the small one closest.
- **Solid ground.** The bottom layer is a GND plane, cut only by a few short crossings. Both layers are poured with GND and stitched with vias next to every ground pad.
- **Power nets** (VBUS, 3V3) use 0.5 mm traces; signals use 0.2 mm.

## Design rules (PCBWay)

| Rule | Value |
|---|---|
| Min track / clearance | 0.15 mm / 0.15 mm |
| Default net class | 0.2 mm track, 0.2 mm clearance |
| Power net class | 0.5 mm track, 0.2 mm clearance |
| Via | 0.6 mm pad / 0.3 mm drill |
| Annular ring | 0.15 mm |
| Copper to board edge | 0.5 mm |

## Lessons learned

The mistakes I made and fixed along the way. These taught me more than the parts that worked on the first try.

- **A symbol/footprint pin mismatch shorted the buttons.** I used a 4-pin switch symbol (`SW_MEC_5G`) with a 2-pad footprint. KiCad mapped both pads to the same side of the contact, so each button was shorted to itself. ERC doesn't catch this. I found it by checking the net of each pad in the PCB and switched to the 2-pin `SW_Push` symbol.
- **A bottom-layer trace can't end on an SMD pad.** SMD pads only exist on the top layer. Every trace that crosses to B.Cu needs a via back up before reaching the pad. The trace looks connected, but it isn't.
- **Route signals before power.** My first 3V3 trace ran under the module's bottom pads and blocked the GPIO fan-out. Signals have fixed paths; power can detour or drop to the bottom layer.
- **Some footprints set the clearance for you.** The USB-C connector has a 0.5 mm pitch, so its pads are 0.2 mm apart. My 0.25 mm net class rule flagged them, so I set the net classes to 0.2 mm, which is still within PCBWay's capabilities.

## Known issues / next revision

- The LED net uses a **via in R9's pad** because the GPIO4/GPIO5 traces box that pad in. It works electrically. For automated assembly I would reroute GPIO5 or order filled vias.
- Add mounting holes.
- Add test points on 3V3, VBUS and GND.

## Repository structure

```
hardware/       KiCad 10 project (schematic, PCB, project rules)
fabrication/    Gerbers, drill files, BOM and pick-and-place (CPL)
docs/           Design notes and images
```

## Tools and references

- KiCad 10
- [ESP32-C3-MINI-1 datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-c3-mini-1_datasheet_en.pdf)
- [ESP32-C3 hardware design guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/index.html)
- [AP2112 datasheet (Diodes Inc.)](https://www.diodes.com/assets/Datasheets/AP2112.pdf)
- EEVblog #859 and #1085 on bypass capacitors

## License

Hardware licensed under [CERN-OHL-P-2.0](LICENSE).

---

José David Gómez Bedoya, Mechatronics Engineer
