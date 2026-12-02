# ⚖️ Ball and Beam System Using a PID Controller

A physical ball-and-beam apparatus that uses a single-loop **PID controller** to hold a rolling ball at a target position. Built around an Arduino Uno as a team project for **EEE305** at the Department of Electrical and Electronic Engineering, BRAC University.

📄 [Project Report (PDF)](ProjectReport.pdf)
📊 [Presentation Slides (PDF)](_Presentation_Slide.pdf)

## Overview

The ball and beam is a classic control-engineering platform: an open-loop unstable, nonlinear plant. A ball rolls along a beam, and a servo tilts the beam so gravity moves the ball toward a set point.

An HC-SR04 ultrasonic sensor measures the ball's position, the Arduino compares it with the set point and computes the PID output, and the SG90 servo adjusts the beam angle. Because the SG90 already closes its own angle loop internally, the project uses **one PID loop** that regulates ball position directly, with no inner/outer cascade.



## Hardware

| Component | Role |
| Arduino Uno | Runs the PID controller |
| HC-SR04 ultrasonic sensor | Measures ball position (trigger: pin 9, echo: pin 10) |
| SG90 positional servo | Tilts the beam (signal: PWM pin 6) |
| 5 V regulated supply | Powers the circuit |
| Wooden base, 30 cm beam, lever and crank arms | Mechanical structure |

**Key dimensions:** 30 cm beam, 7.5 cm crank arm, 11.5 cm maximum height, about 22 cm base footprint, 8 cm height at the fixed end.

## System Modeling

- **SG90 servo:** approximated as a first-order lag, θ(s)/θcmd(s) = 1/(τs + 1), with τ ≈ 0.12 s
- **Ball and beam:** double integrator, R(s)/θ(s) = [g·d / L(1+k)] · 1/s², where k = 2/5 for a solid sphere

## Controller Design

- Set point: **15 cm** from the sensor (the design also targets 10 and 20 cm)
- The PID output is added to a level-beam command of **80°**
- The PID contribution is limited to **±25°**, and the final servo angle is clamped to **40°–130°**
- The integral term is clamped to limit windup
- The controller samples no faster than every **30 ms**
- Gains were tuned manually on the hardware

### Gain sets tested

| Attempt | Kp | Ki | Kd | Observation |
| 1 (baseline) | 4 | 0 | 0.7 | Usable baseline, vibration at peak |
| 2 | 4 | 1.2 | 1.7 | Visible vibration, ball fell off after about 20 s |
| 3 (with filtering) | 1.5 | 0.7 | 0.5 | Vibration reduced, some residual remained |

## Key Finding: Sensor Noise Matters

A higher derivative gain amplified noise from the ultrasonic sensor and caused visible mechanical vibration. The fix was a **two-stage measurement filter** ahead of the PID calculation:

1. **Outlier rejection:** discards single-sample jumps larger than is physically plausible
2. **Exponential smoothing:** reduces remaining measurement noise

With filtering, the response was noticeably calmer. Controller stability depended as much on **measurement quality** as on gain selection.

## On-Device Diagnostics

Instead of using MATLAB, the Arduino sketch computes response characteristics live and reports them over serial every second: peak deviation, steady-state error, percentage overshoot, estimated damping ratio (ζ), and settling time. These were used to compare gain sets directly on the hardware.

## Design Alternatives Considered

Vision-based feedback, fuzzy logic, feedback linearization, state feedback, and Ziegler-Nichols tuning were evaluated. A manually tuned single-loop PID was chosen because it runs on an Arduino Uno, needs no exact plant model, and uses only the available sensors. The team also chose a two-legged support over a single pillar and a larger ball over a marble, which was too small for the ultrasonic sensor to detect.

## Future Work

- Systematic tuning of the filter strength and gains
- Testing performance at several set points (10, 15 and 20 cm)
- Reporting final overshoot, settling time and damping ratio

## Repository Contents
| Project Report (PDF) | Full technical report |
| Presentation Slides (PDF) | Project presentation |



## Course

EEE305, Section 3, Summer 2026. Department of Electrical and Electronic Engineering, BRAC University, Dhaka, Bangladesh.
