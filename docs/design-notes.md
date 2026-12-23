# Design notes

Project `subsea-logger`, revision B, 2026-12-22. All figures are calculated from component values and datasheets. Nothing here has been measured on a board. "Typical" means the datasheet's typical value at 25 C unless stated.

## 1. Requirements and evidence

S1 to S12 come from the specification PDF, D1 to D15 from the README.md of this repository at commit 204207a, which described the intended design.

| ID | Requirement | Evidence | Sheet |
|---|---|---|---|
| S1 | Low-power subsea logger for long-term monitoring | Whole design; power budget in section 11 | 1 to 6 |
| S2 | Pressure, turbidity, dissolved oxygen, temperature | J4 pins 1 to 6, J5 pins 1 to 8 | 5, 6 |
| S3 | Analog front end with signal conditioning | U7, U8 (sheet 5), U9, U10, U11 (sheet 6) | 5, 6 |
| S4 | STM32L432, time-stamped logging to microSD | U5, U6, J3; nets I2C_SCL, I2C_SDA, SPI_SCK, SPI_MISO, SPI_MOSI, SD_CS | 3, 4 |
| S5 | Battery power, power domains, standby, several weeks | U1, U2, U3, U4; nets AFE_EN, SD_EN; section 11 | 2 |
| S6 | Leakage mitigation, protection of high-impedance signals | Nets PD_GUARD, DO_GUARD, DO_REF; section 8 | 6 |
| S7 | Clock that keeps time over temperature | U6 DS3231M, 5 ppm over -45 to 85 C | 4 |
| S8 | Clear functional organisation | One function per sheet, block diagram on sheet 1 | 1 |
| S9 | Grounding and decoupling | GND, GNDA, NT1; 100 nF at every amplifier and at each VDD pin | 2 to 6 |
| S10 | Reliable interconnection of the subsystems | ERC 0 errors; board against schematic 0 differences | all |
| S11 | No ERC errors | 0 errors, 0 warnings on the final files | all |
| S12 | Protection balanced with battery life; leakage and digital noise | Protection adds no standing current at 12 V (section 2); sections 8 and 11 | 2, 5, 6 |
| D1 | STM32L432KBUx | U5 STM32L432KBU6 | 3 |
| D2 | Load switches gate the sensors and the card | U3 (PA8), U4 (PA11) | 2 |
| D3 | Always-on LDO for the clock | U2 TPS71530, net +3V0 | 2 |
| D4 | Instrumentation amplifier for pressure | U7 INA333 | 5 |
| D5 | Transimpedance amplifier for the photodiode | U9 OPA333, R40, C37 | 6 |
| D6 | Buffered oxygen input, bias path 1 Mohm or more | U10, R44 = 10 Mohm | 6 |
| D7 | 1 kohm / 100 nF before each ADC input | R27/C31, R28/C32, R31/C33, R34/C36, R42/C40, R50/C46, R13/C15 | 2, 5, 6 |
| D8 | PMOS reverse-polarity protection | Q1, R1, D2 | 2 |
| D9 | TVS and 100 ohm on the sensor inputs | D4 to D13; R23, R24, R25, R30, R35, R36, R39, R43. DO- has its diode and R47 = 1 kohm | 5, 6 |
| D10 | GND and GNDA joined by one net tie | NT1 | 3 |
| D11 | microSD on SPI, 10 kohm pull-up on chip select | R18 to +3V3_SD | 4 |
| D12 | DS3231M on I2C, 4.7 kohm pull-ups | R15, R16 to +3V0 | 4 |
| D13 | 3.3 V from a converter with a 100 k / 47 k divider | R2, R3, **with R4 = 560 k added**, see section 3 | 2 |
| D14 | 5-pin SWD header | J2: VCC, SWCLK, GND, SWDIO, NRST | 3 |
| D15 | 0.1 uF per VDD pin and 1 uF bulk | C16, C17; **bulk C18 is 4.7 uF** (DS11451 Figure 9); the 1 uF (C19) is on VDDA | 3 |

## 2. Battery input

| Item | Value | Source |
|---|---|---|
| F1 MF-MSMF050/30X-2 | hold 0.5 A, trip 1.0 A, 30 V, at most 1.3 ohm | Bourns MF-MSMF datasheet, electrical table |
| D1 SMAJ16CA | 16 V stand-off, clamps at 26 V | Littelfuse SMAJ series datasheet, electrical table |
| Q1 Si2319CDS | -40 V, VGS limit 20 V, 0.108 ohm at VGS = -4.5 V | Vishay datasheet, specification table |
| D2 BZT52C15 | 13.8 to 15.6 V at 5 mA | Diodes Incorporated datasheet, electrical table |

The 26 V clamp is below the absolute maximum of U1 (38 V), Q1 (40 V) and Q2 (50 V). U2 is rated for 24 V; D3, R5 and C7 slow the surge. With C7 taken as 0.7 uF under bias, a full 10/1000 us pulse gives about 20 V at U2.

D2 limits the gate voltage of Q1 only when the battery is above the zener voltage. At 16 V and the lowest zener voltage the current through R1 is (16 V - 13.8 V) / 100 kohm = 22 uA. At 12 V it is negligible.

## 3. 3.3 V buck converter, U1 LMR33610A

**Output voltage** (LMR33610 datasheet section 9.2.2.3, equation 3; feedback voltage 0.985 / 1.000 / 1.015 V in the electrical characteristics):

    R3 || R4 = 47 k || 560 k = 43.36 k
    VOUT = 1.000 V x (1 + 100 k / 43.36 k) = 3.306 V

Without R4 the result is 1.000 V x (1 + 100 k / 47 k) = 3.128 V. With the reference and the 1 % resistors at opposite extremes the output stays within about 3 %, 3.21 V to 3.40 V. The microcontroller allows 3.6 V (DS11451 Table 21).

**Inductor.** L1 = 10 uH, the value in datasheet Table 9-2 for 3.3 V at 400 kHz.

| Check | Result |
|---|---|
| Minimum inductance, equation 5: 0.36 x VOUT / fSW | 2.98 uH |
| Ripple current at 6 / 12 / 16 V | 0.37 / 0.60 / 0.66 A peak to peak |
| Saturation current of XAL5050-103 | 4.9 A, above the highest high-side limit of U1, 4 A |

The ripple is above the 20 to 40 % of the maximum output current that section 9.2.2.4 suggests at 12 V and above. The table value is kept because the internal compensation is specified for it.

**Capacitors.** 2 x 22 uF at the output, 4.7 uF + 220 nF at the input, 100 nF bootstrap, 1 uF at VCC: all as in Table 9-2. The input capacitors are rated 50 V. Capacitive output ripple by equation 7, with 44 uF nominal and ESR neglected: 0.66 A / (8 x 400 kHz x 44 uF) = 4.7 mV. DC bias lowers the capacitance and raises this figure; the bias curves were not checked.

EN is tied to VIN, which the datasheet allows. PG is not used.

## 4. Load switches, U3 and U4 TPS22917

Rise time at 3.6 V is 1.6 us/pF and turn-on time 3.8 us/pF (TPS22917 datasheet section 7.6).

| Quantity | Calculation | Result |
|---|---|---|
| Rise time, 10 to 90 % | 1.6 us/pF x 2200 pF | 3.5 ms |
| Turn-on time | 3.8 us/pF x 2200 pF | 8.4 ms |
| Inrush into C25 + C26 (10.1 uF) | 10.1 uF x 0.8 x 3.306 V / 3.5 ms | 7.6 mA |
| Discharge, card rail | (100 + 150) ohm x 10.1 uF | 2.5 ms time constant |
| Leakage when off | section 7.5 | 10 nA typical, 100 nA maximum to 85 C |

R6 and R7 hold both switches off during reset.

## 5. Clock supply, U2 and U6

- U6 runs from VBAT with VCC grounded (DS3231M datasheet Figure 5, page 9).
- Timekeeping current, including the averaged temperature conversion: 2 uA typical, 3.0 uA maximum at 3.63 V (page 3), with the 32 kHz output off. EN32KHZ is 1 at power-up, so the firmware must clear it. On VCC the standby current is 130 uA maximum (page 2).
- U2 ground current: 3.2 uA typical (TPS715 datasheet, electrical characteristics).
- Total: 5.2 uA typical.
- I2C active current: 70 uA maximum at 3.63 V (page 3). It flows only during a transfer.
- I2C pull-ups: 2 x 3.0 V / 4.7 kohm = 1.28 mA while both lines are low. This current comes through R5 and drops 1.28 V there. With 0.7 V at D3, U2 then needs a battery of about 5 V. During short transfers C7 to C9 carry the load.

U6 works down to 2.3 V. After the battery is removed, C8 + C9 (11 uF nominal) fall from 3.0 V to 2.3 V. With C23 and C24 the nominal capacitance is 12.1 uF. At the 2 uA of U6 alone this takes 4.2 s; if the ground current of U2 (3.2 uA) also loads the rail it takes 1.6 s, and capacitor bias and tolerance shorten both. Count on a few seconds at most. This is not a backup for a battery change.

**Interrupt level.** R17 is 1 Mohm to +3V0. The worst-case high level at PA0 is 2.68 V; the pin needs 0.7 x 3.306 V = 2.31 V (DS11451 Table 57).

**Control register.** BBSQW must be 1 for an interrupt on the battery pin. It is 0 at first power-up, and INT/SQW is then high impedance while VCC is below the power-fail voltage (page 13). That the bit also gates the alarm interrupt is stated in the Analog Devices note that compares the DS3231 and the DS3231M.

## 6. Battery monitor

    VBAT = V(ADC_VBAT) x (220 k + 47 k) / 47 k = 5.68 x V(ADC_VBAT)

| Quantity | Result |
|---|---|
| Full scale | 3.306 V x 5.68 = 18.8 V |
| Resolution, 12 bit | 4.6 mV |
| Divider current at 16 V | 60 uA, only while VBAT_SENSE_EN is high |
| Gate network R8 + R9 at 16 V | 12 uA, only while VBAT_SENSE_EN is high |
| Gate voltage of Q2 | -VBAT x 1 M / 1.33 M = -0.75 x VBAT; -12 V at 16 V, -19.5 V at the 26 V clamp (limit 20 V) |
| Settling | (220 k parallel 47 k + 1 k) x 100 nF = 4.0 ms; 40 ms is ten time constants |

## 7. Pressure and temperature, sheet 5

**Reference.** VREF = 3.306 V x 10 k / 78 k = 0.424 V, filtered by C34 and buffered by U8. It is the zero level of the pressure, turbidity and oxygen channels, so that small negative signals stay in range.

**Gain.** G = 1 + 100 k / RG (INA333 datasheet, page 1) = 1 + 100 k / 2.00 k = 51.

**Input range.** Two limits apply. The output must stay 50 mV from each rail (page 5). The internal amplifiers A1 and A2 swing by G x Vd / 2 around the common-mode voltage (section 8.2.2.6, page 17), and are taken here to need the same 50 mV; that figure is an assumption.

| | 350 ohm bridge | 1 kohm bridge |
|---|---|---|
| Excitation after R23 = 100 ohm | 2.57 V | 3.01 V |
| Bridge current | 7.3 mA | 3.0 mA |
| Common-mode voltage | 1.29 V | 1.50 V |
| Limit from the output, positive | +55.5 mV | +55.5 mV |
| Limit from A1 and A2 | **+48 mV** | +57 mV |
| Usable range | -7.3 to +48 mV | -7.3 to +55 mV |
| Full-scale signal of a 2 / 3 mV/V sensor | 5.1 / 7.7 mV | 6.0 / 9.0 mV |

One 12-bit step is 15.8 uV at the bridge. A 2 or 3 mV/V sensor therefore uses only about a tenth to a sixth of the range. The gain leaves room for sensors with a higher output. For a low-output sensor, reduce R26 and recalculate both limits.

The excitation and the ADC reference come from the same 3.3 V rail, and ADC_EXC measures the excitation after R23, so the pressure ratio does not depend on the rail voltage. R23 limits a shorted excitation pin to 33 mA.

**Input filter.** 100 ohm with 1 nF from each input to GNDA: 1.6 MHz. 200 ohm with C29 = 100 nF between the inputs: 7.9 kHz, not counting the bridge resistance.

**Temperature.** V(ADC_TEMP) / VDDA = RNTC / (RNTC + 10.0 k). At 25 C the result is half scale and the thermistor dissipates 0.27 mW. R29 is 0.1 %, 25 ppm/K. The 100 ohm of R30 carries no DC current. The conversion to degrees depends on the thermistor chosen.

## 8. Turbidity and dissolved oxygen, sheet 6

**LED.** (3.3 V - 1.35 V) / 200 ohm = 9.7 mA. R35 and R36 (100 ohm each) sit on both sides, so a short on either pin draws at most 33 mA.

**Photodiode stage, U9.**

| Quantity | Calculation | Result |
|---|---|---|
| Transfer | R40 = 1 Mohm | 1 V/uA |
| Full scale | (3.306 - 0.05 - 0.424) V / 1 Mohm | 2.8 uA |
| Bandwidth | 1 / (2 pi x 1 Mohm x 100 pF) | 1.6 kHz |
| Largest input capacitance | C37^2 x 2 pi x R40 x 350 kHz | 22 nF, stated as 20 nF |
| Offset from the amplifier's bias current, 70 / 200 pA | x 1 Mohm | 0.07 / 0.2 mV |

350 kHz is the gain-bandwidth product and 70 pA typical, 200 pA maximum the bias current at 25 C (OPA333 datasheet, page 7).

**Oxygen stage, U10 and U11.** Gain = 1 + 100 k / 4.99 k = 21.04. Range (0.050 - 0.424) / 21.04 = -17.8 mV to (3.256 - 0.424) / 21.04 = +134.6 mV. One 12-bit step is 38 uV at the electrode.

**Bias and leakage budget of the oxygen input.** Leakage current flows through the electrode in parallel with the 10 Mohm bias resistor R44, so a lower sensor resistance reduces the error. The two columns are an example source and an open input.

| Contribution | Current | Error, 10 kohm source | Error, open input |
|---|---|---|---|
| Bias current of U10, typical | 70 pA | 0.7 uV | 0.7 mV |
| Bias current of U10, maximum at 25 C | 200 pA | 2 uV | 2 mV |
| D12, maximum specified at 2.5 V | 10 nA | 100 uV | not applicable |
| D12, typical at 2.5 V | 10 pA | 0.1 uV | 0.1 mV |

D12 returns to DO-, so it sees at most 135 mV instead of 2.5 V, and the real figure is below the table (TPD1E05U06 datasheet, electrical characteristics). The bias resistor itself loads the sensor: 0.1 % for a 10 kohm source, 1 % for 100 kohm. This is a fixed gain error that a calibration removes.

**Guards.** The terminals next to DO+ are the guard pin J5.5 and DO- (J5.7), both at VREF. A leakage path from DO+ to them lies in parallel with the sensor. With a 10 kohm source, 10 Mohm of surface leakage gives an error of 0.1 %. The copper area DO_GUARD around the input node carries the output of U10. The photodiode node and its guard PD_GUARD are at the same voltage, so leakage between them causes no first-order error.

On the finished board the guard copper runs from the terminals to the amplifiers and between the amplifier pins. Measured on the filled copper, ground stays 0.6 mm or more from both input nodes on layer 1, and 0.7 mm or more from their terminal pads on layer 4. On layers 2 and 3, which have no guard, ground and +3V3_AFE stay 1.0 mm from the terminal pads. The guards are under the solder mask.

## 9. Filters and settling

| Filter | Parts | Corner | Time constant |
|---|---|---|---|
| Every ADC input except the battery | 1 k, 100 nF | 1.6 kHz | 0.10 ms |
| Battery input | 39.7 k source and resistor, 100 nF | 40 Hz | 4.0 ms |
| Reference divider | 68 k parallel 10 k, C34 = 100 nF | 183 Hz | 0.87 ms |
| Guard and DO- reference | R41 and R47 = 1 k, C39 and C43 = 1 uF | 159 Hz | 1.0 ms |
| Photodiode amplifier | 1 M, 100 pF | 1.6 kHz | 0.10 ms |
| Oxygen gain stage | 100 k, C44 = 1 nF | 1.6 kHz | 0.10 ms |
| Oxygen buffer input | R45 = 10 k, C41 = 1 nF | 15.9 kHz | 0.01 ms |

The slowest filter in the front end is 1.0 ms. Turn-on time 8.4 ms plus ten time constants gives about 18 ms; the README asks for 20 ms after AFE_EN.

## 10. ADC

The ADC reference is VDDA, 3.306 V nominal; one 12-bit step is 0.807 mV. The total unadjusted error is 4 LSB typical, 5 LSB maximum under the conditions of DS11451 Table 65.

With 1 kohm in series, Table 64 asks for a sampling time of at least 24.5 cycles at 80 MHz on slow channels (limit 1200 ohm). A longer setting costs little here and is recommended.

| Channel | Pin | Range at the pin |
|---|---|---|
| Battery | PA1, IN6 | 0.79 V at 4.5 V to 2.82 V at 16 V |
| Pressure | PA3, IN8 | 0.05 to 3.26 V, zero at 0.424 V |
| Excitation | PA4, IN9 | 2.57 V with 350 ohm, 3.01 V with 1 kohm |
| Temperature | PA5, IN10 | 0 to VDDA |
| Reference | PA6, IN11 | 0.424 V |
| Turbidity | PA7, IN12 | 0.42 to 3.26 V |
| Oxygen | PB0, IN15 | 0.05 to 3.26 V, zero at 0.424 V |

## 11. Power budget

### Standby, typical at 25 C, from the battery

| Load | At 12 V | At 7.2 V | Source |
|---|---|---|---|
| U1, in regulation without load | 25 uA | 25 uA | LMR33610 electrical characteristics, given for 12 V |
| Load on +3V3, 24 uA: divider R2 to R4 23.1 uA, U5 in Stop 2 1.06 uA, U3 and U4 0.02 uA | 11 uA | 19 uA | DS11451 Table 33 (3 V), TPS22917 section 7.5; converter efficiency 60 %, **assumed**, since the datasheet curve ends at 1 mA |
| U2 and U6 | 5.2 uA | 5.2 uA | section 5 |
| **Total** | **41 uA** | **49 uA** | |

Not included: leakage of D1, D3 and Q1, and the self-discharge of the battery. At 16 V, D2 can add up to 22 uA. At 85 C the Stop 2 current alone rises to 9.1 uA typical.

### Loads on +3V3 while active

| Load | Current | Source |
|---|---|---|
| Microcontroller, 16 MHz, Range 1 | 1.8 mA | DS11451 Table 25 |
| Microcontroller, 80 MHz | 8.5 mA | DS11451 Table 25 |
| 350 ohm bridge | 7.3 mA | section 7 |
| 1 kohm bridge | 3.0 mA | section 7 |
| Amplifiers U7 to U11 | 0.12 mA | INA333 50 uA, OPA333 17 uA each |
| I2C pull-ups, both lines low, from +3V0 | 1.28 mA | section 5; only during transfers, not in the example below |
| NTC and reference divider | 0.21 mA | 3.306 V / 20 k and / 78 k |
| Turbidity LED | 9.7 mA | section 8 |
| microSD card | 50 mA | **Assumed.** Use the figure of your card |

### Example

Assumptions: 350 ohm bridge; per reading the microcontroller runs for 1 s at 16 MHz, the front end is on for 250 ms, the LED for 100 ms, and a card write takes 1 s at 50 mA. Converter efficiency 80 % while active, read from LMR33610 Figure 9-7 for 12 V and assumed for 7.2 V. Battery capacities are assumed usable values, not datasheet figures.

| Case | Average at 12 V | Average at 7.2 V |
|---|---|---|
| Reading every 10 min, card written each time | 73 uA, 12 mAh per week | 101 uA, 17 mAh per week |
| Reading every 10 min, card written once an hour | 49 uA, 8 mAh per week | 61 uA, 10 mAh per week |
| Everything on all the time, card written once a minute | 6.9 mA, 1.2 Ah per week | 11.5 mA, 1.9 Ah per week |

| Battery (assumed) | Every 10 min, card each time | Everything on |
|---|---|---|
| 8 alkaline AA cells in series, 12 V, 2.0 Ah usable | about 1100 days | 12 days |
| 2 lithium D cells in series, 7.2 V, 13 Ah usable | about 5300 days | 47 days |

The long figures only show that the electronics are not the limit: self-discharge, cold water and card behaviour will end a deployment first. For a deployment of several weeks the first two duty cycles need well under 0.2 Ah. Continuous operation is limited to days or weeks and needs a battery sized for it.

To estimate another case: average battery current = standby + (charge per reading on +3V3 / interval) x 3.306 V / (VBAT x efficiency).

## 12. Board

| Item | Value |
|---|---|
| Size | 100 mm x 55 mm |
| Layers | 4: 1 signals and ground, 2 ground (GND and GNDA), 3 power (+3V3 and +3V3_AFE), 4 ground and signals |
| Copper | 35 um (1 oz) outer, 15 um (0.5 oz) inner |
| Track, gap, via | 0.20 mm, 0.15 mm, 0.30 mm hole in 0.50 mm pad |
| Width of the battery and +3V3 copper, temperature rise | 1.5 mm or more from J1 to the converter; 3.3 V runs in a plane on layer 3, 0.5 A (the hold current of F1) in 1.5 mm of 35 um outer copper heats it by less than 1 K (IPC-2221, I = 0.048 dT^0.44 A^0.725) |
| Guards and ground split | PD_GUARD and DO_GUARD are copper areas on layers 1 and 4 around the input nodes, from the terminal to the amplifier pin, joined by vias. The input nodes themselves run on layer 1 only. GND and GNDA are 0.5 mm apart at X = 55.6 mm on layers 1, 2 and 4; NT1 joins them beside the analog pins of U5, and the seven signals between the two sides cross next to it. The switched rail +3V3_AFE crosses near U3 |

Four layers were chosen so that the signals on layer 1 run over solid ground on layer 2, with GND and GNDA as separate areas joined at NT1, and so that both 3.3 V rails can be planes. 1 oz outer copper is enough: the largest continuous current is the 0.5 A hold current of F1.

The width of 55 mm follows from the left edge: the two sensor terminals take 38.5 mm and the two M3 mounting holes with their screw heads 13.9 mm.

## 13. Datasheets used

In the repository: STM32L432KB/KC (DS11451 Rev 4), DS3231M, INA333 (SBOS445C), OPA333, CN-0398. From the manufacturers: Texas Instruments LMR33610 (SNVSBI9A), TPS715, TPS22917 (SLVSDW8B), TPD1E05U06; Vishay Si2319CDS; onsemi BSS138; Nexperia BSS84; Diodes Incorporated BZT52C and 1N4148W; Bourns MF-MSMF; Coilcraft XAL50xx; Littelfuse SMAJ.
