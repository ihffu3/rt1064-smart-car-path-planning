<img src="docs/visual/banner.svg" width="100%" alt="RT1064 smart car and path planning" />

<p align="center"><a href="docs/system_architecture.md">Architecture</a> &nbsp;·&nbsp; <a href="results/test_records.md">Test records</a> &nbsp;·&nbsp; <a href="#hardware-demonstration">Vehicle photos</a> &nbsp;·&nbsp; <a href="#pcb-and-circuit-design">PCB</a> &nbsp;·&nbsp; <a href="https://github.com/ihffu3">Yuchang Zhu</a></p>

<h1 align="center">RT1064 smart car and path planning</h1>

<p align="center"><strong>9 maps × 5 runs</strong> · Host-side tests · UART vision input and PID motor control</p>

An embedded robotics project based on the NXP i.MX RT1064. The team integrated vision communication, UART coordinate parsing, task-state control, path planning, and closed-loop motor control on a smart-car platform.

This repository is a documentation-focused demo. It does not include the complete team project, team-private source code, third-party SDK files, or unverified model assets.

## System Overview

The system connects vision input to the RT1064 task workflow, path planner, PID/PWM control chain, motor driver, and vehicle chassis.

![RT1064 smart car system architecture](docs/system_architecture.png)

See [System Architecture](docs/system_architecture.md) for module responsibilities and integration boundaries.

## Hardware Platform

- **NXP i.MX RT1064 MCU:** Main embedded processing and control platform
- **OpenART mini vision module:** Supplies image and coordinate information to the embedded workflow
- **Motor driver:** Interfaces PWM motor-control output with the drive system
- **Sensors:** Encoder and IMU feedback used by the control and task workflows

| NXP i.MX RT1064 core board | OpenART mini vision module |
| --- | --- |
| <img src="demo/photos/rt1064_core_board.jpg" alt="NXP i.MX RT1064 core board" width="520"> | <img src="demo/photos/camera_module.jpg" alt="OpenART mini vision module" width="420"> |

## Personal Contribution

### Team Contribution

The team completed the smart-car system and integrated the vision-side workflow, UART communication, embedded task control, path planning, and motor-control chain.

### Personal Contribution

- Contributed to three-stage task integration across path planning, task-state control, vision communication, coordinate parsing, and PID tuning.
- Maintained staged engineering versions and supported module integration and debugging.
- Built and reviewed host-side offline map tests for the planning workflow.

Early vision, low-level driver, motor-control, and part of the planning code include work from other team members. This repository does not claim individual ownership of the complete system.

## Technical Highlights

- NXP i.MX RT1064 embedded platform with a primarily C11 codebase
- Interrupt-driven UART communication for map and coordinate information
- Task-state control connecting recognition, planning, movement, and return stages
- Grid-based path planning with search, heuristic, deadlock-pruning, and reachability checks
- Encoder feedback, PID tuning, PWM motor output, and embedded debugging

Module notes: [UART coordinate parser](modules/uart_coordinate_parser.md) · [Path planning](modules/path_planning.md) · [PID control](modules/pid_control.md) · [Software flow](docs/software_flow.md)

## Testing

**212 → 203 grid steps** across the three Stage 2 maps in the host-side tests.

The planning workflow was evaluated on nine custom `12 × 16` maps, with five independent runs per map. All recorded runs completed.

| Task stage | Maximum recorded planning time |
| --- | ---: |
| Stage 1 | 2 ms |
| Stage 2 | 13 ms |
| Stage 3 | 22 ms |

The updated workflow used nine fewer grid steps in total, a reduction of approximately 4.2%.

**These are host-side offline tests, not competition field scores or RT1064 on-board timing.** See [Test Records](results/test_records.md) for scope and limitations.

## Hardware Demonstration

| Smart-car overview | Front view | Side view |
| --- | --- | --- |
| <img src="demo/photos/smart_car_overview.jpg" alt="Smart-car hardware overview" width="320"> | <img src="demo/photos/smart_car_front_view.jpg" alt="Smart-car front view" width="320"> | <img src="demo/photos/smart_car_side_view.jpg" alt="Smart-car side view" width="320"> |

## PCB and Circuit Design

The hardware setup includes the main control PCB and a separate motor-driver board used in the vehicle integration.

| Main control PCB | Motor-driver board |
| --- | --- |
| <img src="demo/photos/pcb_main_board.jpg" alt="Smart-car main control PCB" width="560"> | <img src="demo/photos/motor_driver_board.jpg" alt="Smart-car motor-driver board" width="360"> |

## Repository Notes

- The public demo focuses on system architecture, module boundaries, testing records, and hardware documentation.
- Complete team source code and private implementation details are intentionally excluded.
- Approved code excerpts and on-board measurements can be added after ownership and publication scope are confirmed.
