# BLE Asset Tracker  
### Custom PCB Design, Embedded Firmware & System Validation

---

## 1. Project Overview

This project is a complete end-to-end implementation of a **Bluetooth Low Energy (BLE)–based asset tracker**, developed using a **custom-designed PCB** and **embedded firmware**.

The primary objective was to design a **compact, low-power BLE device** capable of advertising a unique identifier for **asset identification and proximity-based tracking**, while gaining hands-on experience in **PCB design, RF considerations, embedded firmware, and hardware validation**.

The project was fully completed, including **schematic design, PCB layout, fabrication, assembly, firmware development, testing, and documentation**.

---

## 2. Key Objectives

- Design a **custom BLE tracker PCB** (no development boards)
- Implement **low-power BLE firmware** suitable for battery operation
- Ensure **reliable BLE advertising and detection**
- Address **RF and antenna placement constraints**
- Validate hardware functionality and power consumption
- Maintain all design artifacts using **Git and GitHub**

---

## 3. System Architecture

### High-Level Operation Flow

1. Device powers ON or wakes from low-power sleep
2. BLE module initializes and starts advertising
3. A unique device identifier is broadcast periodically
4. Nearby BLE-enabled devices can detect the tracker
5. Device enters sleep mode to conserve battery
6. Cycle repeats based on configured advertising interval

---

## 4. Hardware Design

### 4.1 PCB Design

- **Custom 2-layer PCB**
- Designed using **<EasyEDA / KiCad / Altium>**
- Compact footprint optimized for portability
- Proper ground planes and routing practices followed
- Designed with manufacturability and assembly in mind

### 4.2 Major Components

- **BLE SoC:** <exact BLE chip name>
- **Power Source:** Coin cell / Li-ion battery
- **Voltage Regulation:** Low-dropout regulator (LDO)
- **Clocking:** External crystal / internal oscillator (as applicable)
- **Passive Components:** Selected for low leakage and stability

### 4.3 RF & Antenna Considerations

- Antenna placed with **ground clearance and keep-out zones**
- Minimal trace length between BLE SoC and antenna
- Controlled routing near RF section
- Avoided high-speed or noisy signals near antenna region

These design choices were critical to ensure **stable BLE performance** on a compact PCB.

---

## 5. Firmware Design

### 5.1 Firmware Responsibilities

- BLE stack initialization
- BLE advertising with unique device identifier
- Power management and sleep control
- Stable boot and recovery behavior

### 5.2 BLE Functionality

- Configurable BLE advertising interval
- Unique identifier broadcast for asset identification
- Compatible with standard BLE scanner applications
- Tested with multiple mobile devices

### 5.3 Power Optimization Strategy

- Device remains in **sleep mode** when idle
- Active time minimized during BLE advertising
- Unused peripherals disabled to reduce leakage
- Firmware optimized for battery-powered operation

### 5.4 Firmware Structure (Logical)

