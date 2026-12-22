# 🛰️ CubeSat Flight Software (FSW)

> **Status: design and documentation phase.** This repository holds the architecture
> decisions, system requirements and hardware bring-up plan for a 1U CubeSat flight
> software stack. The flight code, tests and CI have not been written yet; they are
> listed in the roadmap below.

A personal portfolio project: a flight software design for a 1U CubeSat with a
Hardware Abstraction Layer (HAL), Fault Detection, Isolation and Recovery (FDIR),
FreeRTOS task scheduling and an on-board anomaly detection payload. The documents
are written in the style of ESA ECSS practices: numbered requirements with a
verification method, and numbered architecture decision records.

---

## 📄 What is in the repository

| Document                                         | Content                                                                                   |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| [ADR.md](ADR.md)                                 | 7 architecture decision records (ADR-001 to ADR-007): C++17, FreeRTOS, HAL, FDIR, TinyML, LoRa, payload computer |
| [REQUIREMENTS.md](REQUIREMENTS.md)               | 37 system and subsystem requirements (SYS, OBC, EPS, ADCS, COMMS, ML, SW), each with a verification method |
| [bringup_guide.md](bringup_guide.md)             | Planned hardware bring-up steps for the STM32F411 and the I2C sensors                     |

---

## 🏗️ Planned architecture

```
┌─────────────────────────────────────────────────────┐
│              Application / Mission Layer             │
│         MissionManager │ FDIR │ TinyML Engine        │
├─────────────────────────────────────────────────────┤
│                   Service Layer                      │
│     Telemetry │ Telecommand │ Storage │ Time         │
├─────────────────────────────────────────────────────┤
│                  Subsystem Layer                     │
│       OBC │ EPS │ ADCS │ COMMS │ Payload             │
├─────────────────────────────────────────────────────┤
│            Hardware Abstraction Layer (HAL)          │
│         IHAL (interface) │ SimulatedHAL │ STM32HAL   │
└─────────────────────────────────────────────────────┘
```

The key decision is the HAL (ADR-003): the subsystems talk only to the `IHAL`
interface, so the same code can later run on a PC simulator and on the STM32 board.

---

## 🛰️ Planned hardware

| Component     | Part                   | Purpose             |
| ------------- | ---------------------- | ------------------- |
| MCU           | STM32F411 (Black Pill) | Main OBC, FreeRTOS  |
| IMU           | MPU-6050               | ADCS, gyro + accel  |
| Magnetometer  | QMC5883L               | ADCS, attitude      |
| Power monitor | INA219 ×4              | EPS monitoring      |
| Temperature   | BMP280                 | Thermal management  |
| Radio         | RFM96W LoRa            | UHF communications  |
| Payload       | Raspberry Pi Zero 2W   | Anomaly detection   |

Design target: average power consumption under 1.5 W (SYS-P-001).

---

## 🗺️ Roadmap

- [x] Architecture decision records (ADR-001 to ADR-007)
- [x] System and subsystem requirements
- [x] Hardware bring-up plan
- [ ] HAL interface and PC simulator
- [ ] FDIR engine
- [ ] FreeRTOS task architecture
- [ ] Unit tests (Google Test) and CI on GitHub Actions
- [ ] Anomaly detection model and Python ground station
- [ ] STM32 bring-up on real hardware
- [ ] LoRa link test and hardware-in-the-loop testing

---

## 👤 Author

**Taif Jalo**, Software Engineering student, Metropolia UAS  
[github.com/taifjalo](https://github.com/taifjalo)
