# 🛰️ CanSat Avionics PCB — Indian Space Lab (ISL)

> Avionics & CanSat Design Internship | Feb 2026 – Mar 2026 | Remote

---

## 📌 Overview

Designed and routed a **2-layer PCB** in EasyEDA for a CanSat mission, integrating dual **STM32F1** microcontrollers with a full sensor suite for **10Hz atmospheric data telemetry**. Simulated flight dynamics in **OpenRocket** using an **AeroTech H135W-6** motor.

---

## 🚀 Simulation Results

| Parameter | Value |
|---|---|
| Motor | AeroTech H135W-6 |
| Projected Apogee | 1,269 m |
| Stability | 1.45 cal |
| Flight Configuration | HP-H135W-6 |


### Rocket Configuration

| 2D Internal Layout | 3D Rocket View |
|---|---|
| ![2D Rocket Design](Simulation/Rocket_Design_2D.png) | ![3D Rocket Design](Simulation/Rocket_Design_3D.png) |


### Flight Profile
![Flight Profile](Simulation/Flight_Profile.png)


### Key Performance Metrics
- **Apogee:** 1269 m
- **Maximum Velocity:** 213 m/s (Mach 0.628)
- **Maximum Acceleration:** 164 m/s²
- **Static Stability Margin:** 1.45 cal

## 🔧 PCB Design

### Components
| Component | Part | Designator |
|---|---|---|
| Microcontroller | STM32F103C8T6 | STM32_PRIMARY, STM32_SECONDARY |
| IMU | MPU6050 | IMU1, IMU2 |
| Altimeter/Barometer | BMP280 | ALT1, ALT2 |
| 3.3V Regulator | AMS1117-3.3 | 3.3V |
| 5V Regulator | AMS1117-5.0 | 5V |
| Battery Connector | JST-PH-2 | LIPO |
| Switch | SS-12D06 | SWITCH |

### PCB Specifications
- **Layers:** 2 (Top & Bottom)
- **Tool:** EasyEDA
- **Data Rate:** 10Hz atmospheric telemetry
- **Power:** LiPo battery with 3.3V & 5V regulation

---

## 📁 Repository Structure

```
CanSat-ISL/
├── PCB/
│   ├── Schematic.pdf
│   ├── PCB_Layout.pdf
│   ├── BOM.csv
│   └── Gerber_Files/
├── Simulation/
│   ├── CanSat_Simulation.ork
│   ├── Flight_Profile.png
│   └── Simulation_Data.csv
├── Docs/
└── README.md
```

---

## 🛠️ Tools & Technologies

![EasyEDA](https://img.shields.io/badge/EasyEDA-PCB%20Design-blue)
![OpenRocket](https://img.shields.io/badge/OpenRocket-Flight%20Simulation-orange)
![STM32](https://img.shields.io/badge/STM32-Microcontroller-green)

- **EasyEDA** — PCB Schematic & Layout Design
- **OpenRocket** — Flight Dynamics Simulation
- **STM32F1** — Dual Microcontroller Architecture
- **MPU6050** — 6-axis IMU
- **BMP280** — Barometer/Altimeter

---

## 🏢 Internship Details

- **Organization:** Indian Space Lab (ISL)
- **Role:** Avionics & CanSat Design Intern
- **Duration:** Feb 2026 – Mar 2026
- **Mode:** Remote

---

## 📄 License

This project is for educational and portfolio purposes.
