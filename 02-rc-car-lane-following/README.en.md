# 02. Autonomous RC Car (Lane Following)

> A split-control architecture: Raspberry Pi handles lane detection, Arduino handles steering and drive
> Team project for Embedded Communication Systems (junior year, spring semester)

[🇰🇷 한국어](README.md) · [🇺🇸 English](README.en.md) · [⬅ Portfolio home](../README.en.md)

---

## Overview

| | |
|------|------|
| **Project** | An RC car that detects lane markings with a camera and follows the driving path |
| **Duration** | Mar 2025 – Jun 2025 (4 months, spring semester of junior year) |
| **Team** | 2 members |
| **Tech stack** | Raspberry Pi, Picamera2, Python, Arduino, C/C++, serial (UART), servo motor, ESC |
| **My role** | Arduino firmware — servo (steering) and ESC (drive) control |
| **Code** | Not public (team repository unavailable) |
| **Related work** | [RCCar_Project](https://github.com/kimyejin-source/RCCar_Project) — groundwork on reading RC receiver PWM signals |

## System architecture

Perception and control were **split across two boards.**

```
┌─────────────────────┐        ┌──────────────────────┐
│   Raspberry Pi      │        │      Arduino         │
│                     │        │                      │
│  Capture via        │ control│  Convert received    │
│  Picamera2 → detect │ ─────▶ │  values into servo / │
│  lane → decide      │ command│  ESC signals         │
│  steering           │        │                      │
└─────────────────────┘        └──────────┬───────────┘
                                          │
                                   ┌──────┴──────┐
                                   │Servo (steer)│
                                   │ESC  (drive) │
                                   └─────────────┘
```

Image processing is computationally heavy, while motor control must emit signals **at a steady,
uninterrupted period.** Running both on one board risks letting the vision workload disturb the
control loop, so we separated them: the Raspberry Pi perceives, the Arduino controls in real time.

## What I did

I owned the **Arduino firmware — servo and ESC control.**

This layer receives the steering decision from the Raspberry Pi and converts it into servo angles and
ESC output. Specifically, I implemented:

- Serial (UART) reception and parsing of commands from the Raspberry Pi
- Steering value → servo angle mapping
- Drive value → ESC signal (PWM) conversion
- Fail-safe handling when no command arrives

`[Recommended] Filling in any of these would make the description much more concrete:`
- `Data format exchanged (a single steering byte? a string?)`
- `Control loop frequency (what Hz?)`
- `Problems encountered and how they were solved (jitter, latency, oversteer...)`

## What I took away

- **Embedded systems designed by role separation.** Rather than packing every function onto one board,
  I experienced splitting the computationally heavy side from the timing-critical side.
- **Actuator control fundamentals.** Servos and ESCs are both PWM-driven but expect different signals.
  I worked through reading datasheets and matching signals myself.
- **The gap between software decisions and physical motion.** Driving tests showed that a steering
  value that is correct in code can be too much or too little on the actual track.

---

`[To be added] Driving footage, wiring diagram, firmware source`
