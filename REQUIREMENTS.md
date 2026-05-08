# System Requirements

> Format follows ESA ECSS-E-ST-10-06C (Technical Requirements)
> Requirement IDs: [SUBSYSTEM-TYPE-NUMBER]

---

## System Level

| ID        | Requirement                                             | Verification |
| --------- | ------------------------------------------------------- | ------------ |
| SYS-F-001 | The satellite SHALL enter SAFE_MODE when battery < 20%  | Test         |
| SYS-F-002 | The OBC SHALL detect subsystem faults within 5 seconds  | Test         |
| SYS-F-003 | The system SHALL execute recovery actions automatically | Test         |
| SYS-F-004 | The watchdog SHALL reset the system if OBC hangs > 5s   | Test         |
| SYS-P-001 | Average power consumption SHALL NOT exceed 1.5W         | Analysis     |
| SYS-P-002 | The system SHALL survive a 45-minute eclipse period     | Analysis     |
| SYS-C-001 | The system SHALL transmit telemetry every 10 seconds    | Test         |
| SYS-C-002 | The ground station SHALL receive packets with < 1% loss | Test         |

---

## OBC Requirements

| ID        | Requirement                                                 | Verification |
| --------- | ----------------------------------------------------------- | ------------ |
| OBC-F-001 | The OBC SHALL schedule all tasks with FreeRTOS              | Inspection   |
| OBC-F-002 | The OBC SHALL run at minimum 8 concurrent tasks             | Inspection   |
| OBC-F-003 | Critical tasks SHALL have higher priority than non-critical | Inspection   |
| OBC-F-004 | The OBC SHALL log all mode transitions                      | Test         |
| OBC-P-001 | OBC active power SHALL NOT exceed 330mW                     | Analysis     |

---

## EPS Requirements

| ID        | Requirement                                                | Verification |
| --------- | ---------------------------------------------------------- | ------------ |
| EPS-F-001 | The EPS SHALL monitor battery voltage every 100ms          | Inspection   |
| EPS-F-002 | The EPS SHALL prevent battery discharge below 10%          | Test         |
| EPS-F-003 | Solar power SHALL be measured with ±5% accuracy            | Test         |
| EPS-F-004 | The EPS SHALL report health status to FDIR                 | Inspection   |
| EPS-P-001 | Solar panels SHALL provide minimum 1.5W in direct sunlight | Analysis     |

---

## ADCS Requirements

| ID         | Requirement                                                   | Verification |
| ---------- | ------------------------------------------------------------- | ------------ |
| ADCS-F-001 | The ADCS SHALL detumble the satellite after deployment        | Test         |
| ADCS-F-002 | Attitude determination accuracy SHALL be < 5°                 | Analysis     |
| ADCS-F-003 | The ADCS SHALL use quaternion representation (no gimbal lock) | Inspection   |
| ADCS-F-004 | The ADCS SHALL read IMU at minimum 20Hz                       | Inspection   |
| ADCS-F-005 | The ADCS SHALL detect IMU failure within 1 update cycle       | Test         |

---

## COMMS Requirements

| ID          | Requirement                                             | Verification |
| ----------- | ------------------------------------------------------- | ------------ |
| COMMS-F-001 | The system SHALL achieve link margin > 3dB at 10km      | Analysis     |
| COMMS-F-002 | Telemetry packets SHALL include timestamp and CRC       | Inspection   |
| COMMS-F-003 | The system SHALL queue up to 20 packets during blackout | Test         |
| COMMS-F-004 | Invalid commands SHALL be rejected with error response  | Test         |

---

## ML / Payload Requirements

| ID       | Requirement                                        | Verification |
| -------- | -------------------------------------------------- | ------------ |
| ML-F-001 | The anomaly detector SHALL run inference in < 10ms | Test         |
| ML-F-002 | False positive rate SHALL be < 5% on nominal data  | Test         |
| ML-F-003 | True positive rate SHALL be > 80% on anomaly data  | Test         |
| ML-F-004 | The ML model SHALL fit in < 256KB flash            | Inspection   |
| ML-F-005 | ML inference SHALL NOT block other tasks           | Inspection   |

---

## Software Quality Requirements

| ID       | Requirement                                             | Verification |
| -------- | ------------------------------------------------------- | ------------ |
| SW-Q-001 | All subsystems SHALL have unit tests                    | Inspection   |
| SW-Q-002 | Test coverage SHALL exceed 80% for safety-critical code | Analysis     |
| SW-Q-003 | All code SHALL pass cppcheck static analysis            | CI           |
| SW-Q-004 | CI pipeline SHALL pass before merge to main             | CI           |
| SW-Q-005 | All ADRs SHALL be documented before implementation      | Inspection   |

---

_Verification methods: Test (T), Analysis (A), Inspection (I), Demonstration (D)_
