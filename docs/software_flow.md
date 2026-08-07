# Software Flow

## Confirmed Task Flow

```mermaid
flowchart TD
    A[Start task] --> B[Request visual information]
    B --> C[Receive UART map / coordinate packets]
    C --> D[Parse and validate received data]
    D --> E[Update task state]
    E --> F[Run path planning]
    F --> G[Generate movement targets]
    G --> H[Encoder / PID / PWM motor control]
    H --> I{Current task finished?}
    I -->|No| B
    I -->|Yes| J[Return or finish]
```

## Flow Responsibilities

1. The vision-side workflow supplies map, classification, and coordinate information.
2. UART interrupt handlers collect data and separate map and coordinate packets.
3. Parsed information is passed into the task state machine.
4. The planner computes the next route segment for the current task stage.
5. Motion targets are executed through encoder feedback, PID control, and PWM motor output.
6. The state machine advances the recognition, planning, movement, and return sequence.

## Debugging Flow

The confirmed project materials include UART/WiFi tuning tools, VOFA+, SWD build/flash records, host-side C tests, and PowerShell test runners. These support a workflow of reproducing an issue, isolating a module, testing on the host when possible, rebuilding the embedded project, and checking vehicle behavior.

## TODO

- Add exact state names only after reviewing which implementation details can be public.
- Add error handling, retry behavior, and timeout diagrams after the final task flow is confirmed.
- Add an on-board trace example with private identifiers and unrelated logs removed.

