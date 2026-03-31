# Rugged Subsea Sensor Fusion & Data Logging System

## Overview

This project focuses on the design and implementation of a **Rugged, Ultra-Low-Power Subsea Sensor Fusion and Data Logging System**. Engineered for long-term environmental monitoring in harsh underwater conditions, the system integrates multiple sensor interfaces with a high-efficiency power management architecture to ensure autonomous operation for extended deployments.

The core of the system is an **STM32L432xx** microcontroller, selected for its superior power-to-performance ratio. The design emphasizes signal integrity, environmental robustness, and reliable data acquisition from sensitive analog sensors such as pressure, turbidity, and dissolved oxygen.

---

## Key Features

### 1. Ultra-Low-Power Architecture
*   **Microcontroller:** STM32L432KBUx (ARM Cortex-M4) optimized for battery longevity.
*   **Power Gating:** Integrated load switches controlled via MCU GPIO to disable power to sensors and the microSD card during standby.
*   **Always-On Timekeeping:** A dedicated low-dropout (LDO) regulator powers the Real-Time Clock (RTC) independently, ensuring continuous time-stamping with minimal current draw.

### 2. Advanced Analog Front-End (AFE)
*   **Multi-Sensor Support:** 
    *   **Pressure:** Precision instrumentation amplifier topology.
    *   **Turbidity:** Transimpedance amplifier for photodiode signal conditioning.
    *   **Dissolved Oxygen (DO):** Buffered high-impedance input with >=1MΩ bias path to prevent signal leakage.
*   **Signal Integrity:** Each analog channel includes an RC filter (1kΩ/100nF) before the ADC input to minimize noise and aliasing.

### 3. System Robustness & Protection
*   **Electrical Protection:** 
    *   Reverse polarity protection using a PMOS-based circuit.
    *   TVS diodes and series resistors (100Ω) on external sensor inputs for transient suppression.
*   **Grounding Strategy:** Split analog (GNDA) and digital (GND) ground planes connected via a single net-tie to minimize digital noise coupling into sensitive measurements.
*   **Environmental Resilience:** Design considerations for high-impedance signal protection in humid and submerged environments.

### 4. Storage & Connectivity
*   **Data Logging:** SPI-based microSD card interface for non-volatile data storage.
*   **Communication:** I2C interface for high-precision timekeeping via the DS3231M RTC.
*   **Debug/Programming:** Standard 5-pin SWD interface (SWDIO, SWCLK, NRST, VCC, GND).

---

## Technical Specifications

| Component | Specification |
| :--- | :--- |
| **Microcontroller** | STM32L432KBUx (Ultra-low-power ARM Cortex-M4) |
| **Real-Time Clock** | DS3231M (I2C interface, ±5ppm accuracy) |
| **Amplifiers** | INA333 (Instrumentation), OPA333 (Zero-drift Op-Amp) |
| **Power Supply** | 3.3V Rail via DC-DC Regulator (100kΩ/47kΩ divider) |
| **Input Protection** | TVS Diodes + PMOS Reverse Polarity Protection |
| **Data Interface** | SPI (microSD), I2C (RTC), SWD (Debug) |

---

## Repository Structure

The following documents and resources are included in this project:

*   **`README.md`**: Project overview and documentation.
*   **`Design a schematic for a rugged.pdf`**: Detailed project requirements and design goals.
*   **`DS3231M.pdf`**: Datasheet for the high-accuracy I2C RTC.
*   **`stm32l432kc.pdf`**: Datasheet for the STM32L4 microcontroller.
*   **`ina333.pdf`** & **`opa333.pdf`**: Datasheets for precision analog components.
*   **`cn0398.pdf`**: Reference circuit note for pH/ORP/DO measurement.
*   **`Reference_Block.png`**: System block diagram.
*   **`rubric-items.csv`**: Design validation and evaluation criteria.

---

## Design Compliance

The schematic has been developed to meet rigorous engineering standards, ensuring:
*   Proper decoupling (0.1uF per VDD + 1uF bulk) for the MCU.
*   4.7kΩ pull-ups on I2C lines and 10kΩ on SPI Chip Select.
*   Zero electrical connectivity errors (ERC verified).

---

## License

This project is provided for educational and engineering validation purposes. All rights reserved.
