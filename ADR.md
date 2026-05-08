# Architecture Decision Records (ADR)

> These records document the **why** behind every major technical decision.
> Following ESA ECSS-E-ST-40C documentation practices.

---

## ADR-001: Programming Language — C++17

**Date**: 2025  
**Status**: Accepted

### Context

Choose the primary language for flight software.

### Decision

C++17 with MISRA C++ inspired restrictions.

### Rationale

- OOP enables clean HAL abstraction without runtime cost
- Templates allow zero-overhead generic code
- RAII ensures deterministic resource management (critical in space)
- `constexpr` enables compile-time computation
- Better than C for large codebases while remaining predictable

### Constraints Applied

- No exceptions (`-fno-exceptions`)
- No RTTI (`-fno-rtti`)
- No dynamic memory allocation after initialization
- No `std::thread` — use FreeRTOS tasks instead

---

## ADR-002: RTOS — FreeRTOS

**Date**: 2025  
**Status**: Accepted

### Context

The satellite has multiple concurrent activities with different timing requirements.

### Decision

FreeRTOS as the real-time operating system.

### Rationale

- Open source (MIT license)
- Official support for STM32F4 family
- Used in multiple real CubeSat missions
- Well-documented, large community
- Preemptive scheduler with priority-based task management
- Lightweight: ~10KB flash footprint

### Alternatives Considered

- **RTEMS**: Used by ESA/NASA, but complex setup, overkill for 1U
- **Zephyr**: Modern, good support, but heavier
- **Bare metal**: Insufficient for concurrent subsystem management

---

## ADR-003: Hardware Abstraction Layer (HAL)

**Date**: 2025  
**Status**: Accepted

### Context

Need to run the same flight software on both a PC simulator and STM32 hardware.

### Decision

Mandatory HAL with pure virtual interface `IHAL`.

### Rationale

- Enables unit testing without hardware (SimulatedHAL)
- Same application code runs on simulator and STM32 (STM32HAL)
- Fault injection for testing (SimulatedHAL::sim_inject_i2c_fault)
- Industry standard in all professional flight software

### Interface Coverage

- I2C (sensors)
- SPI (radio, flash)
- UART (debug, comms)
- GPIO (LEDs, power switches)
- Watchdog
- Non-volatile storage (NVS)
- Timekeeping

---

## ADR-004: FDIR Architecture

**Date**: 2025  
**Status**: Accepted

### Context

Space systems must detect and recover from faults autonomously.

### Decision

Centralized FDIR engine following ESA ECSS standard.

### Rationale

- ESA defines Fault Detection, Isolation, and Recovery as mandatory
- Centralized approach: single point of truth for system health
- Each subsystem reports health via `isHealthy()`
- FDIR registers recovery actions per subsystem
- Fault severity levels: OBSERVATION → WARNING → DISTURBANCE → FAULT → FAILURE

### Recovery Strategy

1. **Detect**: FDIR polls all subsystems each cycle
2. **Isolate**: Identify which subsystem failed
3. **Recover**: Execute registered recovery action
4. **Escalate**: If max retries exceeded → SAFE_MODE

---

## ADR-005: TinyML — Isolation Forest

**Date**: 2025  
**Status**: Accepted

### Context

On-board anomaly detection without sending all raw data to ground.

### Decision

Isolation Forest algorithm, converted to C header for MCU deployment.

### Rationale

- **Unsupervised**: No labeled anomaly data needed
- **Compact**: 50 trees × 256 max_samples ≈ 50–100 KB
- **Fast inference**: < 1ms on STM32 @ 100MHz
- **No dependencies**: Pure C, runs bare-metal
- Used in NASA satellite health monitoring research

### Alternatives Considered

- **Autoencoder (LSTM)**: Better accuracy, but too large for 128KB RAM
- **One-Class SVM**: Good, but slower inference
- **Threshold rules**: Simple but fragile, misses complex correlations

---

## ADR-006: Communication — LoRa 433 MHz

**Date**: 2025  
**Status**: Accepted

### Context

Ground-to-satellite communication for telemetry and commands.

### Decision

RFM96W LoRa module at 433 MHz.

### Rationale

- Range: 10+ km line-of-sight (sufficient for HAB / demo)
- Power: 120mA TX, 10mA RX (acceptable for 2W power budget)
- Data rate: up to 37.5 kbps (sufficient for telemetry packets)
- Cost: ~8€
- SPI interface — compatible with STM32

### Link Budget (simplified)

```
TX Power:        +20 dBm
Path loss (10km): -119 dB  (free space @ 433 MHz)
RX Sensitivity:  -148 dBm
Margin:          +49 dB   ← excellent
```

---

## ADR-007: Payload SBC — Raspberry Pi Zero 2W

**Date**: 2025  
**Status**: Accepted

### Context

TinyML inference requires more compute than STM32 can provide for complex models.

### Decision

Raspberry Pi Zero 2W as payload compute node.

### Rationale

- Quad-core 1GHz ARM — runs Python/TFLite easily
- 512MB RAM — sufficient for ML inference
- Linux — familiar development environment
- Cost: ~18€
- Communicates with OBC via UART

### Risks & Mitigations

- **Not radiation-hardened**: OBC watches via UART heartbeat, resets if needed
- **Power consumption**: Duty-cycled — only on during science mode (20%)
- **Boot time**: ~30s → pre-warm before science window

---

_Last updated: 2025 | Follows ESA ECSS-E-ST-40C sec. 5.4_
