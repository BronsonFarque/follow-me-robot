# Follow-Me Robot

A four-wheel indoor robot built around an NVIDIA Jetson Orin Nano and an ESP32. The Jetson processes camera images and plans motion. The ESP32 controls four TT motors through two TB6612FNG drivers.

## Intended behavior

- **Follow** — A hand gesture selects the person to follow. The robot aims to stay about 1.5 m behind them while avoiding obstacles. If it loses the target, it stops forward motion until it can confirm the same person.
- **Wander** — The robot uses a local obstacle map to choose a clear route without a person to follow.
- **Stop** — A stop request, a close obstacle, or a command timeout should override motion commands.

## How it works

1. Two IMX219 cameras provide stereo images. A YOLO detector locates people, and a gesture classifier checks each person’s crop.
2. The Jetson combines tracking and stereo depth to estimate the target’s position. It projects obstacles into a local, top-down grid.
3. The local planner evaluates short trajectories and selects a forward speed and turn command.
4. The Jetson sends commands over USB serial. The ESP32 checks time-of-flight sensors and command freshness before setting motor PWM.

## Repository layout

| Directory | Contents |
| --- | --- |
| `src/perception/` | Camera capture, detection, tracking and depth |
| `src/planning/` | Obstacle grids and local trajectory planning |
| `src/control/` | Operating modes and Jetson serial interface |
| `firmware/esp32/` | Motor control, proximity checks and watchdog |
| `config/` | Camera calibration, hardware settings and tuning parameters |
| `hardware/pcb/` | KiCad schematics and board layouts |
| `hardware/mechanical/` | Chassis and sensor mounts |
| `docs/` | Wiring, setup notes and test results |
| `tests/` | Automated tests and hardware checks |

## Getting started

This initial commit contains the project structure only. The software, firmware, calibration files and hardware designs still need to be imported. There is no runnable entry point yet.

Keep datasets, recordings and trained weights outside Git. Document model versions and download locations in `docs/` when adding inference code.
