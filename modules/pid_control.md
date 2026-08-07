# PID Motor Control and Tuning

## Role

The confirmed control chain uses encoder feedback, PID adjustment, and PWM output to drive the vehicle motors. It connects planner-generated movement targets to physical motion.

```text
Movement target -> encoder feedback -> PID adjustment -> PWM output -> motors
```

## Confirmed Debugging Workflow

- PID tuning within the embedded motor-control chain
- Encoder-based closed-loop feedback
- PWM motor output
- VOFA+ and UART/WiFi-assisted tuning
- SWD build and flash records for embedded debugging

## Contribution Boundary

Personal participation is confirmed for organizing/integrating the PID-tuning and debugging workflow. The early motor-control and low-level driver code includes team-member work, so no complete controller implementation is published in this demo.

## TODO

- Add only the PID parameters confirmed as part of the final firmware.
- Add sanitized response curves and explain the test conditions.
- Document sampling period, load, battery state, and speed target when those records are available.
- Add an approved controller excerpt after author and license review.

