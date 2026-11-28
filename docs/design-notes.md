# Design notes

My working notes for each block, cleaned up. The order follows the power path: from the connector to the pins.

## 1. USB-C input and protection

**Pinout.** I used the USB 2.0 variant of the receptacle (16 pins). VBUS is on A4/A9/B4/B9 and GND on A1/A12/B1/B12. D+/D− are on A6/B6 and A7/B7, and CC on A5/B5. SBU1/SBU2 are not used and have no-connect flags.

**Why the duplicated data pins.** USB-C is reversible, so the plug can land either way. In USB 2.0 the cable carries a single D+/D− pair, so I join A6 with B6 and A7 with B7 on the board. Because the pins alternate (B7 · A6 · A7 · B6), one of the two joins has to cross to the bottom layer through a short via jump.

**Sink, not source.** The board consumes power from VBUS, so it is a sink. A sink has to present Rd = 5.1 kΩ to GND on each CC pin. A USB-C source only turns on VBUS once it detects Rd. Without those resistors, a C-to-C charger delivers 0 V.

**One resistor per CC pin.** A C-to-C cable connects only one CC line end to end; the other one is used for cable signaling (VCONN). If both CC pins share one resistor, the source sees the wrong resistance and can identify the device as something else. That is what happened with the original Raspberry Pi 4: e-marked cables saw it as an analog audio accessory and didn't power it.

**No USB-to-serial bridge.** The ESP32-C3 datasheet says it has *a full-speed USB PHY integrated in the chip*. D− goes to GPIO18 and D+ to GPIO19. That covers flashing and the serial console with no extra chip.

**Series resistors (22 Ω).** They are source termination: they slow the edges slightly and damp reflections between the driver and the cable. They go close to the chip (the driver), not the connector.

**ESD (USBLC6).** A low-capacitance TVS diode array on D+, D− and VBUS. It goes close to the connector so a discharge is clamped before it travels over the board. Low capacitance matters because the data lines switch millions of times per second: a high capacitance would round off the edges and corrupt the data. The USBLC6 handles ESD and transients, not continuous high-frequency noise filtering. Its VBUS pin has a 100 nF capacitor to GND.

**Shield.** Tied directly to GND to drain ESD and act as a shield. The trade-off: if the host and the board have different ground references, a direct connection can create a ground loop. For a small dev board powered from the same host, direct GND is acceptable. An RC or ferrite to GND is the alternative for noisier setups.

## 2. 3.3 V regulator (AP2112K-3.3)

**LDO.** A low-dropout regulator only needs about 0.1–0.3 V between input and output, instead of the 1.5–2 V of a classic linear regulator, and it is low-noise.

**Dropout and input range.** The minimum VBUS depends on the port: 4.75 V for standard ports and 4.40 V worst case for low-power ports. The AP2112K's max dropout is 0.4 V at 600 mA. Worst case: 4.40 − 0.4 = 4.0 V, which is still above 3.3 V.

**Current.** The ESP32-C3 draws about 340 mA peak during Wi-Fi TX. Espressif recommends a 3.3 V supply that can deliver at least 500 mA, for margin on voltage drops, noise, trace losses and temperature. The AP2112K is rated for 600 mA continuous.

**Thermal.** Peak dissipation: (5 − 3.3) V × 0.34 A ≈ 0.58 W. With θJA = 184 °C/W (SOT-23-5), a continuous load like that would heat the junction by over 100 °C. The Wi-Fi peaks are short bursts, though. At a realistic ~100 mA average, dissipation is ≈ 0.17 W, a rise of about 31 °C. I left copper and GND vias around the regulator to help spread the heat.

**Capacitors.** 1 µF at the input and 1 µF + 10 µF at the output. They matter for stability: an LDO is a feedback loop, and the output capacitor's value and ESR set the phase margin. If the phase shift reaches −180° while loop gain is still ≥ 1, the regulator oscillates. MLCCs also lose a large part of their capacitance under DC bias, so I chose them with voltage margin.

**EN tied to VIN.** The regulator is always on. The AP2112's EN pin has an internal pull-down, so leaving it floating would turn the output off.

## 3. ESP32-C3-MINI-1 module

**Strapping pins.** They set how the chip boots. The C3 has three: GPIO2, GPIO8 and GPIO9. All three have 10 kΩ pull-ups to 3V3 so their state is defined at reset.

**EN.** The chip enable/reset pin. A 10 kΩ pull-up and 1 µF to GND form an RC delay. It holds the chip in reset until the supply is stable, adds noise immunity and avoids a floating pin.

**Decoupling.** 100 nF + 10 µF right at the 3V3 pin, with the 100 nF closest. The capacitor acts as a local charge reservoir for fast current steps (Wi-Fi bursts). Every millimeter of trace between it and the pin adds inductance and reduces its effect.

## 4. Reset and Boot buttons

Holding BOOT (GPIO9 to GND) while pressing RESET (EN to GND) forces the chip into download mode (USB/serial bootloader). Releasing RESET with BOOT released boots the user firmware.

## 5. LED and headers

**LED resistor.** R = (V_supply − V_F) / I_F. With 3.3 V, a typical red LED V_F ≈ 2 V and ~4 mA, that gives ≈ 330 Ω. Check V_F in the datasheet of the actual LED.

**Which pins to break out.** The ones without critical boot functions, plus power and ground. GPIO3–GPIO7 go to J3. UART (TX, RX, 3V3, GND) goes to J2 as a debug port.

## 6. Footprints

A symbol is the functional, abstract representation used in the schematic. A footprint is the 1:1 physical drawing: copper pads, solder mask, paste, silkscreen, courtyard and keepouts.

I used 0603 passives instead of 0402: easier to hand-solder, easier to route, and less DC-bias derating on MLCCs.

If the footprint doesn't match the real part, you can get shorts or swapped signals, a part that doesn't sit on its pads, poor mechanical strength or clearance problems. This board had one real case: a 4-pin switch symbol on a 2-pad footprint, which shorted each button.

## 7. Placement and routing

**Antenna.** The antenna area hangs over the board edge, with a keepout (no copper, vias or components) under it. A 2.4 GHz antenna depends on its near field and its relationship with the ground plane. Copper underneath detunes it, couples into it and distorts the radiation pattern.

**Placement method.**
1. Read which side of the module each pin is on.
2. Place the fixed anchors first: module (antenna at the edge), USB-C at the opposite edge, headers on edges.
3. Put each part on the side of its pin. Use the ratsnest: if the lines cross, the traces will cross.
4. Priority: critical signals (USB pair, decoupling) → power → slow signals → GND (plane).

**Routing.**
- USB pair first, as a differential pair, straight and on the top layer.
- Signals before power: signals have fixed endpoints, while power can detour or drop to B.Cu.
- B.Cu is the ground plane, so I keep it for short crossings only. Every crossing that ends on an SMD pad needs a via back to F.Cu.
- GND poured on both layers, with stitching vias next to every ground pad so the return path is short and both pours act as one ground.
