# Smart Classroom Attendance Counter (CD4026 IC & IR Sensor Based)

An **Arduino-free, pure Digital Logic Design (DLD)** hardware system that automatically counts students entering a classroom in real time and displays the live headcount (`00–99`) on a 2-digit 7-segment LED display.

## Project Overview

Manual attendance tracking in classrooms and lecture halls consumes valuable lecture time and is prone to human error. While many modern solutions rely on microcontrollers or biometric scanners, this project demonstrates how **combinational and sequential digital logic circuits** can solve a real-world automation problem reliably, cost-effectively, and without any software programming.

By placing an **Infrared (IR) transmitter-receiver pair** across a single-file classroom entrance, every student passing through interrupts the IR beam, generating a clean digital clock pulse that increments a cascaded **CD4026 decade counter** network.

## Key Objectives

* **Automated Headcount Tracking:** Accurately count up to **99 students** entering a classroom without manual intervention.
* **Pure Digital Logic Implementation:** Build the entire counting, cascading, and 7-segment decoding pipeline using **CMOS ICs (CD4026BE)** rather than a microcontroller.
* **Noise-Free Pulse Conditioning:** Eliminate false triggers and double-counting using analog-to-digital signal conditioning (NPN transistor, resistors, and decoupling capacitor) paired with a physical single-file entry corridor.
* **Session Reset Control:** Allow instructors to reset the displayed attendance count back to `00` at the start of each new lecture.

## System Architecture & Logical Flow

```
┌───────────────────┐     ┌────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│   IR Tx / Rx      │     │  Signal Shaper &   │     │   CD4026 IC 1       │     │   CD4026 IC 2       │
│  Entrance Sensor  │────▶│  Debounce Stage    │────▶│  (Units: 0–9)       │────▶│  (Tens: 0–9)        │
└───────────────────┘     └────────────────────┘     └──────────┬──────────┘     └──────────┬──────────┘
                                                                │ Pin 5 (CO)                │
                                                                └───────────────────────────┘
                                                                │ a–g                       │ a–g
                                                                ▼                           ▼
                                                     ┌─────────────────────┐     ┌─────────────────────┐
                                                     │  7-Segment Display  │     │  7-Segment Display  │
                                                     │    (Units Digit)    │     │    (Tens Digit)     │
                                                     └─────────────────────┘     └─────────────────────┘
```

### How It Works

1. **IR Detection & Pulse Conditioning:**
   * When a student passes between the entrance guide rails, the reflective **IR Tx/Rx sensor** detects the interruption.
   * An **NPN transistor** stage paired with an **RC filter ($10\,\mu\text{F}$ capacitor and $1\,\text{k}\Omega / 10\,\text{k}\Omega$ resistors)** converts the sensor transition into a sharp, bounce-free rising-edge clock (`CLK`) pulse.

2. **Units Counting (`CD4026 IC 1`):**
   * The conditioned pulse enters **Pin 1 (`CLK`)** of the first **CD4026BE** IC, which integrates a **5-stage Johnson decade counter** and a **7-segment decoder** on a single chip.
   * With **Display Enable In (`Pin 3`)** tied `HIGH` ($+V_{CC}$) and **Clock Inhibit (`Pin 2`)** tied `LOW` (`GND`), the IC increments from `0` to `9` on each rising clock edge and directly drives the **Units** 7-segment digit.

3. **Cascading for Two-Digit Counting (`CD4026 IC 2`):**
   * On every tenth pulse (rolling over from `9` back to `0`), IC 1 outputs a carry signal on **Pin 5 (`Carry Out / CO`)**.
   * This output feeds **Pin 1 (`CLK`)** of the second **CD4026BE** IC, incrementing the **Tens** digit so the display seamlessly counts from `00` to `99`.

4. **Master Reset (`Pin 15`):**
   * Pulsing **Pin 15 (`RST`)** `HIGH` asynchronously clears all internal flip-flops in both ICs, resetting the display to `00` for the next class session.

## Hardware Components (Bill of Materials)

| Component | Specification / Value | Quantity | Role in Circuit |
| :--- | :--- | :---: | :--- |
| **Decade Counter / Decoder IC** | **CD4026BE** (16-Pin DIP CMOS) | 2 | Counts clock pulses (`0–9`) and decodes BCD/Johnson states to 7-segment outputs. |
| **7-Segment LED Display** | **2-Digit Common-Cathode Display** | 1 | Displays real-time student headcount (`00–99`). |
| **IR Sensor Module** | **Reflective IR Tx/Rx** (with $10\,\text{k}\Omega$ trimpot) | 1 | Detects student movement across the entrance doorway. |
| **NPN Transistor** | **BC547** / **2N2222** (TO-92) | 1 | Buffers and squares the IR sensor output into a clean digital `CLK` pulse. |
| **Current-Limiting Resistors** | $220\,\Omega$ / $330\,\Omega$, $\frac{1}{4}\,\text{W}$ | 2 | Protects the 7-segment display LEDs from overcurrent on a $9\text{V}$ supply. |
| **Signal Resistors** | $1\,\text{k}\Omega$ & $10\,\text{k}\Omega$, $\frac{1}{4}\,\text{W}$ | 2 | Transistor base current limiting and `CLK`/`RST` line pull-down stabilization. |
| **Electrolytic Capacitor** | $10\,\mu\text{F}$ ($16\text{V}/25\text{V}$) | 1 | Power supply decoupling and switch/sensor pulse debouncing. |
| **Power Supply** | $9\text{V}$ **DC Battery** + Snap Clip | 1 | Powers the CMOS logic ICs (`3V–18V` rated) and LED segments. |
| **Prototyping Board** | **Dotted Perfboard (Veroboard)** | 1 | Holds all soldered components and interconnections. |

## Applications & Future Enhancements

* **Applications:** Classroom and auditorium attendance tracking, library occupancy monitoring, laboratory safety headcounts, and event entry counters.
* **Future Scope:**
  * Adding a **second IR sensor pair** at the doorway to detect entry versus exit direction using an **Up/Down counter (CD4029 / 74LS192)** for live net room occupancy.
  * Integrating a buzzer alert when classroom seating capacity reaches a preset threshold.
