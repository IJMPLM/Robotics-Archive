<div align="center">

# Robotics-Archive

**An archive of Arduino robotics output**

[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat\&logo=arduino\&logoColor=white)](https://www.arduino.cc/)
[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat\&logo=c%2B%2B\&logoColor=white)](https://isocpp.org/)
[![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey?style=flat)](#)

[Overview](#overview--context) • [Features](#key-features) • [Architecture](#architecture) • [Contributors](#team--contributions) • [Setup](#getting-started) • [Status](#status--license)

</div>

---

## Overview & Context

**Robotics-Archive** is a compilation of Arduino programs produced for **Compilation of Programs for Computational Science (Robotics)** — a Computer Science course requirement at **PLM (3rd Year, 2nd Semester)**.

The archive captures the full spectrum of a hardware-oriented robotics course: from raw sensor reading (color, distance, light, IR) to coordinated actuation (multi-servo arms, DC motor drivetrains, LED indicators). Each program tackles a distinct robotics problem — object detection, color-based sorting, remote control, light tracking, and manual calibration — as standalone, self-contained Arduino sketches.

## Key Features

- **Color-sorting robotic arm** (`Arm_Robot.ino`) — Reads an RGB color sensor, identifies the dominant color of an object, and executes a full 9-step pick-and-place sequence to sort objects into Red / Green / Blue containers.
- **IR remote-controlled car** (`IR_RemoteControlCar`) — Decodes 9 commands from a standard IR remote into differential-drive motor patterns, with a built-in **watchdog auto-stop failsafe**.
- **Solar-tracking "sunflower"** (`LDR_Sunflower.ino`) — Steers a 2-axis servo mount toward the brightest light source by comparing four photoresistors.
- **Ultrasonic LED bar indicator** (`Ultrasonic_LED.ino`) — Converts ultrasonic distance readings into a 7-LED bar-graph display, like a parking sensor.
- **LED animation suite** (`LED_Pattern1–3.ino`) — Running-light and push/pop stack animations driving a 7-LED bar.
- **Serial calibration tool** (`robot_manual.ino`) — A serial-command protocol (`b10`, `1-5`, `c5`) to incrementally tune servo angles against the physical robot without re-flashing.

## Architecture

Every sketch runs on an Arduino board and follows the same **sense → decide → actuate** pattern:

```mermaid
flowchart LR
    subgraph INPUT ["Sensors (Input)"]
        RGB["RGB Color Sensor<br/>(S0–S3 control pins)"]
        IRP["IR Proximity Sensor<br/>(Sharp-style analog)"]
        LDR["4x Photoresistors (LDR)"]
        US["Ultrasonic Distance<br/>(trig/echo)"]
        IRC["IR Remote Receiver"]
    end

    subgraph CORE ["Arduino Board"]
        A["C++ Sketch<br/>sense → decide → actuate"]
    end

    subgraph OUTPUT ["Actuators (Output)"]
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
| `Ultrasonic_LED.ino` | Distance-to-LED bar indicator | Echo pulse timing → distance mapping |
| `LED_Pattern1–3.ino` | LED bar animation sketches | Sweep patterns, manual stack-based push/pop |
| `robot_manual.ino` | Serial servo calibration utility | Incremental serial command protocol |

## Tech Stack & Highlights

| Category | Details |
|---|---|
| **Language** | C++ (Arduino) |
| **Toolchain** | Arduino IDE, Serial Monitor for logging & calibration |
| **Libraries** | `Servo`, `IRremote` |
| **Hardware** | Servo motors, DC motors + driver, RGB color sensor, IR proximity sensor, IR remote & receiver, ultrasonic sensor, photoresistors, LEDs |

**Notable technical decisions:**

- **Gradual servo stepping to protect payloads.** Instead of snapping servos to target angles, all arm sketches step 1 degree at a time (`slowMove` / `moveServoGradual`) with tuned inter-step delays — this eliminated jerking that was throwing picked objects off the clamp mid-transfer.
- **Failsafe auto-stop on the IR car.** Because IR remotes don't have an inherent "release" signal, the car tracks `millis()` against the last received command and force-stops the motors if no signal arrives within 200 ms — a watchdog pattern adapted for an embedded control loop.
- **Ratio-normalized color classification.** Rather than fragile absolute RGB thresholds, the arm sketches normalize red/green/blue readings into percentages and classify the dominant channel with a tolerance window — making sorting robust to ambient light and object distance changes.

## Team & Contributions

An 8-member team collaboration: the whole group designed and crafted the physical robots, while the core programs were written by the programming leads.

| Member | Role | Focus |
|---|---|---|
| **Iwag, John Michael** | **Programming** | **Core robotics programs and firmware logic** |
| **Del Rosario, Juana Mari** | **Programming** | **Core robotics programs** |
| **Magaan, Frieda Marie** | **Programming** | **Core robotics programs** |
| Abundo, Jonalene Ryza | Construction & Testing | Robot building and physical validation |
| Aliswag, Karylle Vinces | Construction & Testing | Robot building and physical validation |
| Cayacap, Faith | Construction & Testing | Robot building and physical validation |
| Mulleno, Jeshaiah | Construction & Testing | Robot building and physical validation |
| Peña, Sydney Angeleve | Construction & Testing | Robot building and physical validation |

## Getting Started

These are standalone Arduino sketches — there is no build script or single entry point. To explore or run any program:

**Prerequisites**

- [Arduino IDE](https://www.arduino.cc/en/software) 
- A compatible Arduino board (e.g. Arduino UNO)
- Libraries: **Servo** (built-in) and **IRremote** (via Library Manager, required only for the IR car)
- Wiring for each build 

**Running a sketch**

```bash
# 1. Clone the repository
git clone https://github.com/IJMPLM/robotics-archive.git

# 2. Open any sketch in the Arduino IDE (e.g., Arm_Robot.ino)

# 3. Select your board and COM port under Tools, then Upload
```

Most sketches log sensor readings to the Serial Monitor at **9600 baud** for live debugging; `robot_manual.ino` reads incremental calibration commands (`b`, `1`, `c` + a number) from the Serial Monitor to tune servo angles.

## Status & License

> **Status: Archived.** This repository is a frozen snapshot of coursework (PLM, 3rd Year, 2nd Semester) and is not under active development. It is preserved as a reference of the team's work.

---

<div align="center">

*Built as part of the Compilation of Programs for Computational Science (Robotics), PLM*

</div>