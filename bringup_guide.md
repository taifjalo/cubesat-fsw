# Hardware Bring-up Guide

> Step-by-step guide for bringing up CubeSat FSW on real hardware.
> Assumes you have received the components from the BOM.

---

## Required Equipment

```
✅ STM32F411 Black Pill
✅ ST-Link V2
✅ USB-UART CP2102
✅ MPU-6050 (IMU)
✅ QMC5883L (Magnetometer)
✅ INA219 (×2 minimum)
✅ BMP280
✅ Breadboard + jumper wires
✅ PC with STM32CubeIDE installed
```

---

## Phase 1: STM32 Alone (Day 1)

### Wiring: ST-Link → STM32F411

```
ST-Link V2          STM32F411 Black Pill
─────────           ────────────────────
SWDIO    ──────────  DIO  (PA13)
SWCLK    ──────────  CLK  (PA14)
GND      ──────────  GND
3.3V     ──────────  3.3V  ← power from ST-Link
```

### Step 1: Blink LED (Hello World)

1. Open STM32CubeIDE → New Project → Board: STM32F411CEU6
2. In CubeMX: enable PA5 as GPIO_Output (built-in LED)
3. Generate code
4. In `main.c` while loop:

```c
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
HAL_Delay(500);
```

5. Flash → LED blinks ✅

### Step 2: UART Debug Output

```
STM32F411          USB-UART CP2102
──────────         ───────────────
PA2 (TX)  ──────── RXD
PA3 (RX)  ──────── TXD
GND       ──────── GND
```

In CubeMX: USART2 → Asynchronous, 115200 baud, PA2/PA3

```c
// In main.c — retarget printf to UART
int __io_putchar(int ch) {
    HAL_UART_Transmit(&huart2, (uint8_t*)&ch, 1, HAL_MAX_DELAY);
    return ch;
}
```

Open PuTTY / minicom at 115200 baud → should see output ✅

---

## Phase 2: I2C Sensors (Day 2)

### Wiring: All Sensors on I2C1

```
STM32F411          All Sensors (parallel)
─────────          ──────────────────────
PB6 (SCL) ──┬───── SCL of MPU-6050
             ├───── SCL of QMC5883L
             ├───── SCL of INA219 #1
             └───── SCL of BMP280

PB7 (SDA) ──┬───── SDA of MPU-6050
             ├───── SDA of QMC5883L
             ├───── SDA of INA219 #1
             └───── SDA of BMP280

3.3V ────── VCC of all sensors
GND  ────── GND of all sensors
```

> ⚠️ Add 4.7kΩ pull-up resistors on SDA and SCL to 3.3V

### Expected I2C Addresses

```
0x68  MPU-6050  (AD0 = GND)
0x0D  QMC5883L
0x40  INA219 #1 (A0=GND, A1=GND)
0x41  INA219 #2 (A0=VCC, A1=GND)
0x76  BMP280    (SDO = GND)
```

### Run I2C Scan

Flash `tests/bringup/i2c_scan.c` → open serial terminal.

Expected output:

```
=== I2C Scan ===
Found: 0x0D <- QMC5883L (Mag)
Found: 0x40 <- INA219 #1 (EPS)
Found: 0x41 <- INA219 #2 (EPS)
Found: 0x68 <- MPU-6050 (IMU)
Found: 0x76 <- BMP280 (Temp)
Total: 5 devices
```

If a device is missing → check wiring, check power, check pull-ups.

---

## Phase 3: FSW Integration (Week 2)

### Compile HAL for STM32

```bash
# In your STM32CubeIDE project, add these source files:
hal/src/STM32HAL.cpp
subsystems/eps/src/EPS.cpp
subsystems/adcs/src/ADCS.cpp
subsystems/obc/src/OBC.cpp
mission/FDIR.cpp
```

### Include paths to add in CubeIDE

```
hal/include
subsystems/eps/include
subsystems/adcs/include
subsystems/obc/include
mission
```

### First FSW Test

In `main.c`:

```c
#include "STM32HAL.hpp"
#include "EPS.hpp"
#include "ADCS.hpp"

STM32HAL hal;
EPS      eps(10.0f);
ADCS     adcs(hal);

int main(void) {
    HAL_Init();
    SystemClock_Config();
    MX_I2C1_Init();
    MX_USART2_UART_Init();

    eps.initialize();
    adcs.initialize();

    while (1) {
        eps.update(0.1f);
        adcs.update(0.1f);

        printf("%s\r\n", eps.getTelemetry().c_str());
        printf("%s\r\n", adcs.getTelemetry().c_str());
        HAL_Delay(1000);
    }
}
```

---

## Common Problems & Solutions

| Problem                       | Cause               | Solution                                |
| ----------------------------- | ------------------- | --------------------------------------- |
| No I2C devices found          | Missing pull-ups    | Add 4.7kΩ to 3.3V on SDA+SCL            |
| MPU-6050 WHO_AM_I = 0xFF      | Not connected       | Check SDA/SCL not swapped               |
| STM32 not detected by ST-Link | Power issue         | Use 3.3V from ST-Link, not USB          |
| Garbage on UART               | Wrong baud rate     | Set PuTTY to 115200                     |
| Hard fault                    | Stack overflow      | Increase task stack in FreeRTOSConfig.h |
| Watchdog reset loop           | Task takes too long | Increase watchdog timeout or optimize   |

---

## Logic Analyzer Guide

Use Sigrok + PulseView to debug I2C:

1. Connect: CH0 → SCL, CH1 → SDA, GND → GND
2. PulseView → Add decoder → I2C
3. Set CH0 = SCL, CH1 = SDA
4. Trigger on falling edge of SDA
5. You should see address + data bytes

This is invaluable for debugging sensor communication.

---

_Next step after bring-up: [FreeRTOS Integration](freertos_integration.md)_
