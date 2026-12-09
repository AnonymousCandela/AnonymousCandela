# Hi, I'm Durrice Léa Tahoc Wokam 

**Computer Engineering** undergraduate student at the Université du Québec en Outaouais (UQO), Canada.
I'm interested in **FPGA digital design**, **embedded systems** and **hardware/software integration**.

##  Skills

| Area | Tools and technologies |
|---|---|
| Digital design | VHDL, finite state machines, UART, Intel Quartus Prime, Cyclone V (DE1-SoC) |
| ASIC flow | RTL-to-GDS, Cadence Genus (synthesis), Cadence Innovus (place & route), SDC timing constraints, TSMC 65 nm |
| Verification | VHDL / Verilog testbenches, gate-level simulation with SDF back-annotation, NCSim / SimVision, Questa / ModelSim |
| Embedded | C on ESP32-S3 (ESP-IDF, QEMU), Zephyr RTOS (STM32), Arduino (C/C++), TensorFlow Lite Micro, MQTT, UART / I²C / SPI / CAN, PWM motor control, interrupts |
| Control | State-space modelling, pole placement, energy-based swing-up, MATLAB / Simulink, Quanser SRV02 test bench |
| Tools | Python, Git / GitHub, Linux |
| Instrumentation | Experimental calibration, statistical analysis of measurements |
| Documentation | Technical writing, keeping documentation consistent with the implementation |

## Featured projects
### [Data-Attack-Resilient TinyML — DC Motor Monitoring](https://github.com/AnonymousCandela/moteur-tinyml) ·  *In progress*
TinyML anomaly detection for an IoT DC motor that stays reliable when sensor data is forged, injected or replayed, and tells a real fault apart from a data attack.

* Physics-based DC motor simulator (electrical, mechanical, thermal) with 4 fault types and 5 sensor-data attacks: injection, modification, frozen value, replay, noise.
* INT8 neural network (3,845 parameters, 7.5 KB) running in TensorFlow Lite Micro on ESP32-S3 firmware under QEMU, matching the Python reference on 999 of 1,000 test windows.
* Two defence layers: HMAC-SHA256 with an anti-replay counter, and physical-consistency checks (electrical residual, noise fingerprint, active watermark). In simulation: 95.6 % of attacked windows detected, 99.9 % safe decisions when a real fault is masked (5 seeds).
* Validated on real motor measurements (Paderborn University dataset): frozen temperature detected 99.7 % of the time, replay only 34 %, a documented limitation.
* End-to-end MQTT pipeline (Mosquitto) and an interactive Streamlit dashboard to replay attack scenarios.

*CYB6053 course project (IoT & embedded systems security) · UQO · Fall 2026 ·*
*Project documentation is in French.*

### [Real-Time Battery Enclosure Monitoring and Safety — Zephyr + Linux](https://github.com/AnonymousCandela/Surveillance-Enceinte-Batteries-Temps-Reel) ·  *Completed*
Distributed real-time system that watches a simulated battery enclosure (or industrial electronics cabinet), detects abnormal temperature trends and puts the enclosure in a safe state, even when supervision or the network goes down.

* Two-domain architecture on the Arduino UNO Q: STM32U585 under Zephyr RTOS handles acquisition, decision, fan control, watchdog and CAN; the QRB2210 under Linux runs a Python supervision tool. Safety never depends on Linux.
* Eight Zephyr tasks with response-time analysis: no missed deadline measured, even under 50.5 % CPU load. Priority-inheritance mutex cut T_CONTROLE blocking from 15.96 ms to 0.019 ms.
* Overheat-to-protection latency requirement (≤ 200 ms) measured on the oscilloscope: 52.1 to 129.3 ms over 60 trials in three configurations, 0 overrun. 50 ms acquisition period held with jitter ≤ 0.07 ms.
* State machine and UPPAAL timed automata (15 safety and liveness queries) checked against measurements; safe re-arming logic validated with 17 re-arms and 0 spurious trips.
* CAN at 500 kbit/s between two UNO Q boards (Adafruit CAN Pal transceivers) with a second node for heartbeat and commands; alarms, accepted and rejected commands, and bus loss and recovery verified on the physical bus.

*GEN1483 Real-Time Systems · UQO · Fall 2026 · Team of two*
*Project documentation is in French.*

### [Rotary Inverted Pendulum — State-Feedback Control and Swing-Up](https://github.com/AnonymousCandela/pendule-inverse-rotatif)

Swings a pendulum up from its hanging position and balances it upright on a real Quanser SRV02 + ROTPEN bench.

- State-space model (Euler-Lagrange, linearized 4×4 model including motor dynamics) and pole placement through the companion form, checked with MATLAB `place()`.
- Energy-based nonlinear swing-up controller that hands over automatically to the balance controller when |α| < 12°.
- On the real bench: maximum pendulum deviation **8.5°** (spec < 15°) and maximum motor voltage **3.7 V** (spec < 10 V); results match the simulation.

*GEN1743 Digital Control · UQO · Winter 2026 · Team of two*
*Project documentation is in French.*

### [DC Motor Monitoring — Arduino + FPGA](https://github.com/AnonymousCandela/surveillance-moteur-fpga)

Real-time embedded system that classifies a DC motor's condition as **NORMAL**, **DEGRADED** or **FAULT** from its speed and current.

- Full FPGA pipeline in VHDL: UART reception, frame decoding and checksum validation, threshold classifier, state transmission.
- State changes confirmed over 3 consecutive measurements, while faults are applied immediately for safety.
- 115,200 baud UART link between an Arduino Mega 2560 (5 V) and a DE1-SoC board (3.3 V).

*GEN5001 internship · UQO · Summer 2026*
*Project documentation is in French.*

### [Multifunction Address Register — ASIC flow in 65 nm](https://github.com/AnonymousCandela/registre-ar-asic-65nm)

4-bit multifunction address register taken from VHDL all the way to physical layout with the Cadence RTL-to-GDS flow.

- Synthesis with Genus on TSMC 65 nm standard cells: 22 cells, no timing violation (+9.2 ns setup slack at 100 MHz).
- Place and route with Innovus, with connectivity and geometry checks passing.
- Functional, post-synthesis and post-layout simulations with SDF back-annotation.

*GEN1333 Integrated Circuit Design · UQO · Winter 2026 · Team of four*
*Project documentation is in French.*

### [Automated Railway Level Crossing — FPGA](https://github.com/AnonymousCandela/passage-a-niveau-fpga)

Level crossing controller written entirely in VHDL on a DE1-SoC board.

- Redundant train detection in both directions with four HC-SR04 ultrasonic sensors.
- Servo-driven barrier (50 Hz PWM), traffic lights, "STOP" message on 7-segment displays and audible alarm.
- Obstacle detection on the track and PIN-protected manual mode.

*GEN1243 Digital Systems Design · UQO · Fall 2024 · Team of three*
*Project documentation is in French.*

### [Obstacle-Avoiding Robot — Arduino Uno](https://github.com/AnonymousCandela/Robot-Eviteur-d-obstacles)

Autonomous mobile robot that detects obstacles and reacts to avoid collisions.

- Distance measurement with an HC-SR04 ultrasonic sensor mounted on a scanning servo.
- Dual DC motor control through an L298N H-bridge with PWM speed control.
- Wiring diagram, demo video and full project report included.

*INF1643 Computer Architecture II · UQO · Winter 2024 · Team of two*
*Project documentation is in French.*

## Languages

French · English
