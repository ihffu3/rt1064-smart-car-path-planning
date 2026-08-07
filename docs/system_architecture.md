# System Architecture

![RT1064 smart car system architecture](system_architecture.png)

## Architecture Scope

This diagram presents the confirmed integration path of the smart car system. It focuses on the interfaces between vision input, embedded task processing, path planning, motor control, and vehicle hardware. It does not imply individual ownership of the complete system.

## Module Responsibilities

### Vision Layer

- **OpenART mini Camera:** Provides the vision-side input used by the vehicle workflow.
- **Image/Coordinate Information:** Represents the visual and coordinate data prepared for transmission to the embedded controller.

### Communication Layer

- **UART Communication:** Transfers vision and coordinate information to the RT1064-side receive and parsing workflow.

### Embedded Control Layer

- **NXP i.MX RT1064:** Serves as the main embedded processing platform and connects communication, task logic, planning, and control.
- **Coordinate Parser:** Decodes received coordinate information and makes it available to the task workflow.
- **Task State Machine:** Coordinates task stages and determines when planning and motion-control actions are executed.

### Planning Layer

- **Path Planning:** Processes the current task and map information to produce movement steps or targets for the control workflow.

### Control Layer

- **PID Controller:** Adjusts motor-control output as part of the closed-loop tuning workflow.
- **PWM Motor Control:** Converts control commands into PWM output for the motor driver.

### Hardware Layer

- **Motor Driver:** Interfaces the RT1064 control output with the vehicle motors.
- **Vehicle Chassis:** Contains the mechanical platform and drive components that execute the requested movement.

## Integration Boundary

The architecture describes team-level system integration. Confirmed personal participation includes connecting the path-planning, task-state, vision-communication, coordinate-parsing, and PID-tuning workflows; it does not claim that the complete system or every module was developed independently.
