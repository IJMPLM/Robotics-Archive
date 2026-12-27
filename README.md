<div align="center">

# Robotics-Archive

**An archive of Arduino robotics output**

[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Status](https://img.shields.io/badge/Status-Archived-lightgrey?style=for-the-badge)](#status)
[![Type](https://img.shields.io/badge/Type-Academic_Project-blue?style=for-the-badge)](#overview--context)

[Overview](#overview--context) • [Features](#key-features) • [Architecture](#architecture) • [Contributors](#team--contributions) • [Setup](#getting-started)

</div>

---

## Overview & Context

**Robotics-Archive** is a compilation of standalone Arduino sketches covering sensor reading (color, distance, light, IR) and coordinated actuation (multi-servo arms, DC motor drivetrains, LED bars). Each program addresses a distinct robotics task including object detection, color-based sorting, remote control, light tracking, and manual calibration.

| | |
|---|---|
| **Background** | Compilation of Programs — *Computational Science (Robotics)* |
| **Course** | PLM Computer Science, 3rd Year, 2nd Semester |
| **Task Goal** | Build and program hardware-oriented robotics systems using Arduino |

---

## Key Features

- **Color-sorting robotic arm** (`Arm_Robot.ino`) — Reads an RGB color sensor, identifies the dominant color of an object, and executes a 9-step pick-and-place sequence to sort objects into Red, Green, or Blue containers.
- **IR remote-controlled car** (`IR_RemoteControlCar`) — Decodes 9 IR remote commands into differential-drive motor patterns with a watchdog auto-stop failsafe.
- **Solar-tracking "sunflower"** (`LDR_Sunflower.ino`) — Steers a 2-axis servo mount toward the brightest light source by comparing four photoresistors.
- **Ultrasonic LED bar indicator** (`Ultrasonic_LED.ino`) — Converts ultrasonic distance readings into a 7-LED bar-graph display.
- **LED animation suite** (`LED_Pattern1–3.ino`) — Running-light and push/pop stack animations driving a 7-LED bar.
- **Serial calibration tool** (`robot_manual.ino`) — Serial-command protocol (`b10`, `1-5`, `c5`) to incrementally tune servo angles without re-flashing.

---

## Architecture

Every sketch runs on an Arduino board and follows a **sense → decide → actuate** loop:

```mermaid
flowchart LR
    subgraph INPUT["Sensors (Input)"]
        RGB["RGB Color Sensor<br/>(S0–S3 control pins)"]
        IRP["IR Proximity Sensor<br/>(Sharp-style analog)"]
        LDR["4x Photoresistors (LDR)"]
        US["Ultrasonic Distance<br/>(trig/echo)"]
        IRC["IR Remote Receiver"]
    end

    subgraph CORE["Arduino Board"]
        A["C++ Sketch<br/>(sense → decide → actuate)"]
    end

    subgraph OUTPUT["Actuators (Output)"]
        ARM["Servo Arm<br/>(2–4 servos)"]
        MOT["DC Motor Driver<br/>(In1–In4, differential drive)"]
        LED["7-LED Bar"]
        SER["Serial Monitor<br/>(logging + calibration)"]
    end

    RGB --> A
    IRP --> A
    LDR --> A
    US --> A
    IRC --> A

    A --> ARM
    A --> MOT
    A --> LED
    A --> SER
```

### Repository Contents

| File | Description | Key Techniques |
|---|---|---|
| `Arm_Robot.ino` | 4-servo pick-and-place color sorter | Gradual servo stepping, `pulseIn` RGB reading |
| `colorSensirngTwoJointRobotArm.ino` | 3-servo arm gated by IR proximity | Ratio-normalized color classification with tolerance |
| `ColorSensorRGB.ino` | Color sensor test/calibration sketch | Channel-multiplexed RGB sampling, ratio normalization |
| `IR_RemoteControlCar` | IR remote-controlled robot car | Command decoding, `millis()` failsafe auto-stop |
| `LDR_Sunflower.ino` | Light-tracking 2-axis servo mount | Differential light sensing across 4 LDRs |
| `Ultrasonic_LED.ino` | Distance-to-LED bar indicator | Echo pulse timing to distance mapping |
| `LED_Pattern1–3.ino` | LED bar animation sketches | Sweep patterns, manual stack-based push/pop |
| `robot_manual.ino` | Serial servo calibration utility | Incremental serial command protocol |

---

## Tech Stack & Highlights

| Layer | Technology |
|---|---|
| **Language** | C++ (Arduino) |
| **Libraries** | `Servo`, `IRremote` |
| **Hardware** | Servo motors, DC motors + driver, RGB, IR, ultrasonic, and LDR sensors, LEDs |
| **Tools** | Arduino IDE, Serial Monitor |

**Notable technical decisions:**

- **Gradual servo stepping:** Arm sketches step 1 degree at a time (`slowMove` / `moveServoGradual`) with tuned inter-step delays to prevent jerking that could drop picked objects mid-transfer.
- **Failsafe auto-stop on the IR car:** Tracks `millis()` against the last received IR command and force-stops the motors if no signal arrives within 200 ms.
- **Ratio-normalized color classification:** Normalizes RGB readings into percentages and classifies the dominant channel with a tolerance window for robustness against ambient light changes.

---

## Team & Contributions

| Member | Role | Contributions |
|---|---|---|
| **Iwag, John Michael** | **Programming** | **Core robotics programs and firmware logic** |
| Del Rosario, Juana Mari | Programming | Core robotics programs |
| Magaan, Frieda Marie | Programming | Core robotics programs |
| Abundo, Jonalene Ryza | Construction & Testing | Robot building and physical validation |
| Aliswag, Karylle Vinces | Construction & Testing | Robot building and physical validation |
| Cayacap, Faith | Construction & Testing | Robot building and physical validation |
| Mulleno, Jeshaiah | Construction & Testing | Robot building and physical validation |
| Peña, Sydney Angeleve | Construction & Testing | Robot building and physical validation |

---

## Getting Started

**Prerequisites:** [Arduino IDE](https://www.arduino.cc/en/software), a compatible Arduino board (such as an Arduino UNO), and the `Servo` (built-in) and `IRremote` (Library Manager, for the IR car) libraries.

```bash
# Clone the repository
git clone https://github.com/IJMPLM/robotics-archive.git
cd robotics-archive
```

1. Open any `.ino` sketch in the Arduino IDE (e.g., `Arm_Robot.ino`).
2. Select your board and COM port under **Tools**, then click **Upload**.
3. Open the **Serial Monitor** at `9600` baud for live sensor logs or to send calibration commands in `robot_manual.ino`.

---

## Status

**Archived** — Frozen snapshot of coursework (PLM, 3rd Year, 2nd Semester), preserved as a reference with no further development.
