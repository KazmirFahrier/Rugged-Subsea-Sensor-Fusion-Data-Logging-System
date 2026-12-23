# Rugged Subsea Sensor Fusion & Data Logging System

A battery-powered data logger for long underwater deployments, as a KiCad 10 project named `subsea-logger`. It measures pressure, temperature, turbidity and dissolved oxygen, stamps the readings with a temperature-compensated clock and writes them to a microSD card. Between readings the sensors and the card are switched off.

**Status: ready to fabricate, not yet built or tested.** Order REV B: upload [`fab/subsea-logger-fabrication.zip`](fab/subsea-logger-fabrication.zip) with the options in [fab/README.md](fab/README.md). The board itself is not waterproof and needs a dry pressure housing. Firmware is not part of this repository.

## The board

| | |
|---|---|
| Microcontroller | STM32L432KBU6 (Cortex-M4, UFQFPN32) |
| Main supply | LMR33610ADDAR buck converter, 3.306 V, always on |
| Clock supply | TPS71530 linear regulator, 3.0 V, always on, feeds only the clock |
| Switched rails | 2 x TPS22917 load switch: analog front end, microSD card |
| Clock | DS3231MZ+, 5 ppm, I2C |
| Storage | microSD socket Molex 47219-2001, SPI |
| Pressure | INA333 instrumentation amplifier, gain 51, for a resistive bridge |
| Temperature | 10 kohm NTC against a 10.0 kohm 0.1 % resistor |
| Turbidity | LED driver, and OPA333 transimpedance amplifier, 1 V/uA, for a photodiode |
| Dissolved oxygen | OPA333 buffer with driven guard and 10 Mohm bias path, then OPA333 with gain 21 |
| Input protection | Polymer fuse, SMAJ16CA, P-channel MOSFET against reversed battery; TPD1E05U06 and a series resistor at the sensor terminals |
| Battery | 4.5 V to 16 V at a screw terminal. No battery holder or charger on the board |
| Debug | 5-pin SWD header |
| PCB | 100 mm x 55 mm, 4 copper layers, 1.6 mm, ENIG |
| Design size | 134 parts to fit, 52 BOM lines, 6 schematic sheets |

## Schematic, sheet by sheet

| Sheet | File | Contents |
|---|---|---|
| 1 | `subsea-logger.kicad_sch` | Block diagram, supply rails, mounting holes and fiducials |
| 2 | `power.kicad_sch` | Battery input and protection, buck converter, clock supply, two switched rails, battery monitor |
| 3 | `mcu.kicad_sch` | Microcontroller, decoupling, SWD header, the tie between the two grounds |
| 4 | `storage.kicad_sch` | DS3231M clock and microSD socket |
| 5 | `afe-pressure-temperature.kicad_sch` | Sensor terminal J4, bridge excitation and amplifier, NTC, 0.424 V reference |
| 6 | `afe-turbidity-oxygen.kicad_sch` | Sensor terminal J5, LED driver, photodiode amplifier, dissolved-oxygen buffer and gain stage |

## Power

```
J1 -> F1 (fuse) -> D1 (surge) -> Q1 (reverse polarity) -> +BATT, 4.5 V to 16 V
+BATT -> U1 buck            -> +3V3      microcontroller, always on
+BATT -> D3, R5 -> U2 LDO   -> +3V0      clock U6 only, always on
+3V3  -> U3 load switch     -> +3V3_AFE  amplifiers and sensors   (AFE_EN, PA8)
+3V3  -> U4 load switch     -> +3V3_SD   microSD card             (SD_EN, PA11)
+3V3  -> FB1                -> VDDA      ADC supply and reference
```

Both enable lines have pull-down resistors, so both switched rails are off during reset.

| Mode | On | Typical battery current at 12 V, 25 C |
|---|---|---|
| Standby | Buck converter, clock, microcontroller in Stop 2 | about 41 uA, calculated |
| Measuring | Plus the analog front end. A 350 ohm bridge takes 7.3 mA and the turbidity LED 9.7 mA from the 3.3 V rail while they are on | Depends on the duty cycle |
| Logging | Plus the card | Depends on the card |

With one reading every 10 minutes the calculated average is about 73 uA at 12 V, or 12 mAh per week. The assumptions behind this, and other cases, are in [docs/design-notes.md](docs/design-notes.md). These figures are calculated, not measured.

## Sensor interfaces

| Terminal | Function | Range at the terminal |
|---|---|---|
| J4.1 to J4.4 | Pressure bridge: EXC+, SIG+, SIG-, EXC- | -7 mV to +48 mV with a 350 ohm bridge, -7 mV to +55 mV from about 1 kohm |
| J4.5, J4.6 | NTC thermistor, 10 kohm at 25 C | Ratiometric: V/VDDA = R / (R + 10.0 kohm) |
| J5.1, J5.2 | Turbidity LED: anode, cathode | 9.7 mA at a forward voltage of 1.35 V, switched by PB1 |
| J5.4 | Photodiode cathode | 0 to 2.8 uA |
| J5.3, J5.5 | Guard, marked GUARD on the board: photodiode anode and its screen | At 0.424 V. **This is not ground.** A ground connected here puts a bias on the photodiode |
| J5.6, J5.7 | Dissolved-oxygen electrode: DO+, DO- | -17 mV to +134 mV |
| J5.8 | Cable screens | |
| J1.1, J1.2 | Battery +, battery - | 4.5 V to 16 V, measured through a switched divider with a full scale of 18.8 V |

The oxygen input suits a sensor that produces a voltage of its own, such as a galvanic probe with its load resistor. It gives no polarising voltage for a polarographic (Clark) cell.

With no bridge connected, the inputs of U7 have no DC path and the pressure reading is undefined.

## What "rugged" means here

Provided on the board:

- **Battery input.** 0.5 A polymer fuse, 16 V bidirectional surge suppressor, and a P-channel MOSFET that blocks a reversed battery.
- **Sensor pins.** A TPD1E05U06 protection diode on every signal, excitation, LED and guard pin. In series are 100 ohm, except at DO- and the guard pins, which have 1 kohm (R47, R41). The bridge excitation and the LED pins are limited to 33 mA into a short circuit.
- **Leakage.** The photodiode, its cable screen and its guard copper are all at the reference voltage, so moisture between them sees no voltage. The buffer U10 drives guard copper around the oxygen input at the input's own potential. The protection diodes of these two inputs return to the guard or to the electrode reference, not to ground, so their leakage has almost no voltage to drive it.
- **Noise.** The analog front end has its own ground, GNDA, joined to GND at the single net tie NT1. Every ADC input has a 1 kohm / 100 nF filter. The buck converter sits at the battery end of the board, the sensor terminals at the other end.
- **Rails that can be switched off**, so that no sensor or card is powered while the logger sleeps.

Assumed, and to be provided by whoever builds the instrument:

- A **dry pressure housing** with cable penetrators. The board itself is not waterproof.
- **Conformal coating** after cleaning, with the terminals, the SWD header, the card socket and the test points masked. Guards reduce the effect of leakage, but do not replace a clean board.
- Strain relief for the sensor cables.

Not provided: galvanic isolation of the sensors, protection against lightning or long exposed cables, a backup cell for the clock, a leak detector, redundancy. No pressure, vibration, salt-fog, ESD or EMC test has been made.

## Files

| File | Contents |
|---|---|
| `subsea-logger.kicad_pro` | Project settings: board minimums, net classes, severities |
| `subsea-logger.kicad_sch` | Root schematic. The other five `*.kicad_sch` files are its sub-sheets |
| `subsea-logger.kicad_pcb` | The board |
| `docs/design-notes.md` | Requirements with the evidence for each, calculations, power budget |
| `fab/` | Fabrication and assembly data: two archives, their files unpacked, and a [description](fab/README.md) |
| `Design a schematic for a rugged.pdf` | The one-page specification the design answers |
| `Rugged Subsea Sensor Fusion & Data Logging System.md` | The same text as this README, under the project's full name |
| `Reference_Block.png` | Figure 1 of Analog Devices CN-0398, a reference circuit. It is not the block diagram of this board, which is on sheet 1 |
| `cn0398.pdf` | Analog Devices circuit note CN-0398, soil moisture and pH measurement |
| `stm32l432kc.pdf`, `DS3231M.pdf`, `ina333.pdf`, `opa333.pdf` | Datasheets |

## Opening the project

Open `subsea-logger.kicad_pro` with KiCad 10.0 or newer. All symbols and footprints are embedded in the schematic and board files, so no extra library is needed. In the 3D view U1, F1 and J3 show only their pads: their footprints name models that KiCad 10.0.6 does not contain.

## Fabrication status

Upload [`fab/subsea-logger-fabrication.zip`](fab/subsea-logger-fabrication.zip) to the fabricator and, for assembly, [`fab/subsea-logger-assembly.zip`](fab/subsea-logger-assembly.zip). [fab/README.md](fab/README.md) lists the options for the order form.

The board needs a standard 4-layer process with 1 oz outer copper: 0.20 mm tracks, 0.15 mm gaps, 0.30 mm via holes in 0.50 mm pads or larger. The part outlines on the legend are 0.12 mm lines, finer than some fabricators print; the fabrication notes allow them to be widened. The legend keeps 0.15 mm or more from every solder mask opening. KiCad does not compare the graphics of a footprint with its own pads, so this was measured on the Gerber files: the closest is 0.17 mm, at 0.008 mm per pixel. Eight vias under U1 and U5 are open on the top, see the fabrication notes.

The checks were run with KiCad 10.0.6 on 2026-12-22, with the zones refilled.

| Check | Result |
|---|---|
| ERC | 0 errors, 0 warnings |
| DRC | 0 errors, 0 unconnected items, 20 warnings, explained below |
| Board against schematic | 0 differences |
| Nets rebuilt from Gerber and drill files against the IPC-D-356 netlist | 707 test points on 100 nets, no net split, no two nets joined except GND and GNDA at the net tie |
| Checks a fabricator runs on incoming data | No finding: no gap under 0.13 mm, no copper under 0.16 mm, no mask opening that exposes two nets |
| Plot variants | The plot without aperture macros gives the same image, the X2 plot the same drawing commands, on all 11 layers |

The DRC warnings:

| Warning | Part | Reason |
|---|---|---|
| `footprint_type_mismatch` | U1 | A surface-mount part whose exposed pad contains plated vias. KiCad expects the through-hole type |
| `lib_footprint_mismatch` | F1 | The pads follow the land pattern of the Bourns datasheet, and the courtyard follows the pads. Both differ from the KiCad library |
| `lib_footprint_mismatch` | D1 | The part is bidirectional, so the diode symbol and the cathode bar of the library footprint are removed |
| `lib_footprint_mismatch` | TP1 to TP16 | The legend ring is 0.05 mm larger in radius than in the library, so that it keeps 0.19 mm from the pad |
| `missing_courtyard` | NT1 | The net tie is copper only |

ERC and DRC have no exclusions. The project switches no DRC check off. KiCad 10 leaves two checks off by default, `track_not_centered_on_via` and `tuning_profile_track_geometries`, and the project does not switch them on. A run with both on gives the same 20 warnings and nothing else. ERC uses KiCad's default severities.

### What was checked and what was not

Anyone can repeat these checks from the files in this repository:

- ERC of the schematic, and DRC of the board with refilled zones and the comparison with the schematic.
- The netlist in the Gerber and drill files against the IPC-D-356 netlist in `fab/fabrication/`.
- The guards: on layer 1, ground copper stays 0.6 mm or more from the input nodes of the photodiode and oxygen channels.

The pin numbers of the integrated circuits, transistors and diodes were compared with the makers' datasheets. The footprints were compared with these documents:

| Parts | Document |
|---|---|
| J3 | Molex drawing SD-47219-001, rev G: pad positions and contact order |
| J1, J4, J5 | Phoenix Contact data of PT 1,5/ 2-3,5-H and MPT 0,5: pitch, hole, pin |
| F1 | Bourns MF-MSMF datasheet, land pattern style 2 |
| L1 | Coilcraft document 908-4 |
| U1 to U4, U7 to U11, D4 to D13 | Land patterns and package drawings in the Texas Instruments datasheets |
| U5 | ST DS11451, figures 31 and 32 |
| U6 | Package drawing 21-0041 |
| D1 | Littelfuse SMAJ series |
| D2, D3 | Diodes Incorporated BZT52C and 1N4148W datasheets, SOD-123 pads |
| Q1 / Q2 / Q3, Q4 | Vishay Si2319CDS / Nexperia BSS84 / onsemi BSS138, SOT-23 |
| J2 | Wurth Elektronik datasheet of 61300511121: pitch, hole, pin |

For the thick-film resistors, the order codes and body sizes were compared with the Yageo RC and Panasonic ERJ-P datasheets. For the capacitors, value, voltage, dielectric, tolerance and case size of every order code were compared with the schematic.

Not checked:

- **No board has been built.** Every electrical figure here is calculated from datasheet values.
- Of the capacitors, only C21 was compared with a maker's sheet. The case sizes of all others (C1, C2, C5 to C7, C9, C11, C14, C18, C25, C27, C28, C37, C41, C44, the nine 1 uF and the twenty-one 100 nF parts) come from distributor pages or from the case code in the order code. Those of FB1 and the thin-film resistors come from distributor pages.
- The loss of capacitance of C1 and C5 to C7 under DC voltage.
- How far the cover of J3 opens. The Molex drawing gives no angle.

## Revisions

| Revision | Data issue | Published in | Changes |
|---|---|---|---|
| REV A | 1 | commits 3314710, cd915bd | First version. Never built |
| REV A | 2 | commit 52bd31c | Larger pads at F1, J3 moved by 0.4 mm and F1 by 0.2 mm, terminals J1, J4 and J5 by 0.1 mm or less, five capacitor order codes, legend. The copper differs from issue 1 although the legend still reads REV A. Never built |
| REV B | 3 to 5 | commit 17ff950; later commits change documents only | Courtyard of F1 corrected. J3 and F1 moved by 0.50 and 0.35 mm so that both have room, and the tracks near the card socket routed again. Designators beside their parts, larger legend rings at the test points. Issues 4 and 5 have clearer notes and drawings; their Gerber and drill files are those of issue 3 |

Order only REV B.

## Design decisions and assumptions

- **3.3 V divider.** The former README ([commit 204207a](https://github.com/KazmirFahrier/Rugged-Subsea-Sensor-Fusion-Data-Logging-System/blob/204207a56da1591f1d603aeaed24ef97e14102df/README.md)) asks for a 100 kohm / 47 kohm divider. That gives 3.3 V only with a 1.055 V reference. The chosen converter has a 1.000 V reference, so R4 (560 kohm) sits in parallel with the 47 kohm and sets 3.306 V. Without R4 the output would be 3.128 V.
- **Microcontroller decoupling.** 100 nF at each VDD pin and 4.7 uF bulk, as the ST datasheet asks. The 1 uF of the former README is on VDDA.
- **The clock runs from its battery pin**, with VCC grounded. It then takes 2 uA typical instead of up to 130 uA.
- **No backup cell.** Time is lost when the battery is changed. Set the clock after every battery change.
- **Temperature channel, LED driver and measurement of battery, excitation and reference voltage** were added. The specification names temperature; the former README has no circuit for it.
- **Reverse-polarity FET.** The zener D2 limits the gate voltage of Q1. Its tolerance starts at 13.8 V, so near a 16 V battery it can draw up to about 22 uA through R1.
- **Board size** is an assumption, since the specification gives none. The width of 55 mm is what the two sensor terminals and the corner mounting holes need. The sensor terminals are at one short end, the battery terminal at the other.
- **Supply of parts.** Lifecycle and stock were read from distributor pages on 2026-12-22. Q1 (Si2319CDS) and C37 are not recommended for new designs, and two distributors no longer sell L1, which Coilcraft still lists. Some other parts were on back order. C5 and C6 (CL31A226KAHNNNE) are in production, but Digi-Key had none and quoted 61 weeks; LCSC had stock. Check before ordering.
- **Card access.** The cover of the card socket J3 swings upwards. The housing must leave space above it.
- **Mounting holes** are not plated and have no copper within 3.3 mm of their centre on the outer layers, so that metal standoffs do not connect the circuit to the housing.
- **Temperature range.** The microcontroller is the -40 to 85 C grade and the clock is specified from -45 to 85 C. The range of the memory card and of the battery is up to the user.

## Notes for the firmware

- **Clock alarm.** To wake the microcontroller by alarm, set BBSQW = 1 and INTCN = 1, and A1IE or A2IE = 1, in the DS3231M control register (0Eh). BBSQW is 0 at first power-up, and because the clock runs from its battery pin, the interrupt output then stays high impedance and the alarm never arrives. Clear the alarm flag after waking: while the output is low, R17 draws 3 uA.
- **Clock start.** After first power-up the oscillator starts only with the first valid I2C address write.
- **Clock current.** Clear EN32KHZ (bit 3 of the status register 0Fh). It is 1 at power-up, and the 2 uA of the clock holds only with the 32 kHz output off.
- **I2C transfers.** The pull-ups take up to 1.28 mA through R5 while both lines are low. Keep transfers short when the battery is below about 5 V.
- **Battery reading.** Set VBAT_SENSE_EN (PA2), wait 40 ms, sample PA1, clear PA2. VBAT = 5.68 x V(PA1).
- **Analog front end.** Set AFE_EN (PA8), wait at least 20 ms for the rail and the reference filters, then sample. Allow more if the sensor needs it. Clear AFE_EN afterwards.
- **Turbidity.** Sample with TURB_LED (PB1) off and on and subtract, to remove ambient light.
- **microSD on.** Configure SD_CS (PA15), SCK (PB3) and MOSI (PB5) before setting SD_EN (PA11). MOSI has no pull-up. Wait at least 20 ms for the rail before the first command. Its turn-on time is 8.4 ms typical.
- **microSD off.** Finish the write, drive CS, MOSI and SCK low, then clear SD_EN. Otherwise the card is fed through its signal pins.
- **Zero levels.** The three amplifiers rest at VREF (0.424 V). Sample VREF (PA6) and the bridge excitation (PA4) with each reading.

| Pin | Function | Pin | Function |
|---|---|---|---|
| PA0 | Clock interrupt, wake-up | PA8 | AFE_EN |
| PA1 | Battery voltage | PA9, PA10 | I2C SCL, SDA |
| PA2 | VBAT_SENSE_EN | PA11 | SD_EN |
| PA3 | Pressure | PA13, PA14 | SWDIO, SWCLK |
| PA4 | Bridge excitation | PA15 | SD_CS |
| PA5 | Temperature | PB0 | Dissolved oxygen |
| PA6 | Reference | PB1 | Turbidity LED |
| PA7 | Turbidity | PB3, PB4, PB5 | SPI SCK, MISO, MOSI |

PA12, PB6, PB7, PC14 and PC15 are not connected.

## License

This project is provided for educational and engineering validation purposes. All rights reserved.
