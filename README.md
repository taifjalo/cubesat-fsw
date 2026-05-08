# 🛰️ CubeSat Flight Software (FSW)

[![CI](https://github.com/taifjalo/cubesat-fsw/actions/workflows/ci.yml/badge.svg)](https://github.com/taifjalo/cubesat-fsw/actions/workflows/ci.yml)
[![Tests](https://github.com/taifjalo/cubesat-fsw/actions/workflows/ci.yml/badge.svg?label=tests)](https://github.com/taifjalo/cubesat-fsw/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://isocpp.org/)
[![FreeRTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green.svg)](https://freertos.org/)

A professional-grade **1U CubeSat Flight Software Stack** featuring a full
Hardware Abstraction Layer (HAL), ESA-inspired FDIR, FreeRTOS task scheduling,
and on-board TinyML anomaly detection.

> Developed as a portfolio project targeting space software engineering roles.
> Architecture follows ESA ECSS-E-ST-40C software engineering standards.

---

## ✨ Features

| Feature              | Description                                                      |
| -------------------- | ---------------------------------------------------------------- |
| **HAL Architecture** | Clean separation — same code runs on Simulator & STM32F411       |
| **FreeRTOS Tasks**   | 8 real-time tasks with priority scheduling & deadline guarantees |
| **FDIR Engine**      | ESA-standard Fault Detection, Isolation & Recovery               |
| **TinyML**           | On-board Isolation Forest anomaly detection (no cloud needed)    |
| **Ground Station**   | Python live telemetry dashboard with anomaly visualization       |
| **Full Test Suite**  | Google Test unit tests + CI/CD on GitHub Actions                 |
| **ECSS Docs**        | Architecture Decision Records + system requirements              |

---

## 🏗️ Architecture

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

---

## 🚀 Quick Start

### Prerequisites

```bash
# Ubuntu / WSL
sudo apt install cmake g++ libgtest-dev python3-pip

# Python dependencies
pip install pyserial matplotlib numpy scikit-learn
```

### Build & Run Simulator

```bash
git clone https://github.com/taifjalo/cubesat-fsw.git
cd cubesat-fsw
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
./cubesat_sim
```

### Run Tests

```bash
cd build
ctest --output-on-failure
```

### Ground Station Dashboard

```bash
python3 ground_station/dashboard.py --port COM3
# or simulation mode (no hardware needed):
python3 ground_station/dashboard.py --simulate
```

---

## 📁 Repository Structure

```
cubesat-fsw/
├── hal/                    # Hardware Abstraction Layer
│   ├── include/IHAL.hpp   # Pure interface
│   ├── include/SimulatedHAL.hpp
│   ├── include/STM32HAL.hpp
│   └── src/
├── subsystems/             # OBC, EPS, ADCS, COMMS, Payload
├── services/               # Telemetry, Storage, Time
├── mission/                # MissionManager, FDIR
├── ml/                     # TinyML anomaly detection
├── ground_station/         # Python dashboard
├── tests/                  # Google Test unit tests
├── docs/                   # ADRs, requirements, diagrams
└── .github/workflows/      # CI/CD pipelines
```

---

## 🛰️ Hardware Target

| Component     | Part                   | Purpose             |
| ------------- | ---------------------- | ------------------- |
| MCU           | STM32F411 (Black Pill) | Main OBC — FreeRTOS |
| IMU           | MPU-6050               | ADCS — gyro + accel |
| Magnetometer  | QMC5883L               | ADCS — attitude     |
| Power Monitor | INA219 ×4              | EPS monitoring      |
| Temperature   | BMP280                 | Thermal management  |
| Radio         | RFM96W LoRa            | UHF communications  |
| Payload       | Raspberry Pi Zero 2W   | TinyML inference    |

**Total BOM Cost: ~91€**

---

## 📊 Mission Profile

- **Orbit**: LEO 400–600 km
- **Form factor**: 1U CubeSat (10×10×11.35 cm)
- **Average power**: ~0.72W
- **Comms**: LoRa 433 MHz, up to 10 km range
- **Mission**: On-board AI anomaly detection demo

---

## 🧪 Test Coverage

```
subsystems/eps     ████████████████████ 100%
subsystems/adcs    ████████████████░░░░  80%
mission/fdir       ██████████████████░░  90%
hal/simulated      ████████████████████ 100%
services/telemetry ████████████░░░░░░░░  60%
```

---

## 📖 Documentation

- [Architecture Decision Records](docs/ADR.md)
- [System Requirements](docs/REQUIREMENTS.md)
- [ADCS Theory](docs/adcs_theory.md)
- [TinyML Pipeline](docs/tinyml_pipeline.md)
- [Hardware Bring-up Guide](docs/bringup_guide.md)

---

## 🗺️ Roadmap

- [x] Software Simulator (HAL + all subsystems)
- [x] FDIR engine (ESA ECSS-inspired)
- [x] FreeRTOS task architecture
- [x] TinyML training pipeline
- [x] Python ground station dashboard
- [ ] STM32HAL.cpp (hardware bring-up)
- [ ] FreeRTOS on real hardware
- [ ] LoRa link test
- [ ] Hardware-in-the-Loop testing
- [ ] Engineering Model integration
- [ ] ECSS-compliant technical report

---

## 📜 License

MIT License — see [LICENSE](LICENSE)

---

## 👤 Author

**Taif** — Software Engineering Student, Metropolia UAS  
[github.com/taifjalo](https://github.com/taifjalo)

> _"Space software is not about being in space — it's about the discipline
> of building software that cannot fail."_
