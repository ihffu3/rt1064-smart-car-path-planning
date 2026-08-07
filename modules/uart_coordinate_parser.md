# UART Map and Coordinate Parser

## Role

The RT1064 firmware uses interrupt-driven UART reception to obtain map and coordinate information from the vision side. The confirmed project record identifies separate packet handling for a `0xAA` map header and a `0xBB` coordinate header.

The parser connects visual information to the embedded task flow:

```text
Vision output -> UART receive buffer -> packet state -> map/coordinate data -> task state machine
```

## Confirmed Engineering Points

- UART receive interrupts and buffered data handling
- Separate receive states for map and coordinate packets
- Coordinate-data parsing before task execution
- Communication between the vision-side workflow and the RT1064 controller
- Integration with task-state and path-planning modules

## Contribution Boundary

Personal participation is confirmed for organizing/integrating the vision-communication and coordinate-parsing interface within the larger task flow. The complete UART driver and vision-side implementation are team work and are not included here.

## TODO

- Add a sanitized packet-format table after field lengths, terminators, and validation rules are reviewed.
- Add an approved parser excerpt only after author and license checks.
- Add packet-loss and malformed-packet test records if available.

