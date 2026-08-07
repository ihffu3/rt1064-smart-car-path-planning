# Path Planning

## Role

The path-planning module processes grid-map tasks and supplies route segments to the task state machine. The confirmed material records BFS, Dijkstra/A* baselines, bounded weighted A*, heuristic matching, deadlock pruning, and reachability checks across multi-stage box-pushing tasks.

## Engineering Constraints

- Control search size under RT1064 static-memory and timing constraints
- Coordinate multiple boxes, targets, obstacles, and return paths
- Keep the planner compatible with the task-state and UART data flow
- Compare route length, turns, and planning time without treating host timing as board timing
- Maintain fallback behavior while integrating planning changes

## Recorded Evaluation

- Nine custom `12 x 16` maps
- Five independent runs per map
- All recorded runs completed
- Maximum host-side offline planning times: 2 ms, 13 ms, and 22 ms across the three stages
- Stage 2 total route length: 212 to 203 grid steps across three maps, approximately 4.2%

These measurements are host-side offline results and are not competition field scores or RT1064 on-board timing.

## Contribution Boundary

Personal contribution is confirmed for planning/task-flow integration, maintaining staged engineering versions, and constructing/reviewing the offline test workflow. Some earlier planning code contains team-member work, so this demo documents behavior and results without publishing the complete implementation.

## TODO

- Select code excerpts whose authorship and license allow public release.
- Add pseudocode only after checking it against the final approved implementation.
- Add board-side memory usage and timing when measured on the RT1064.
- Add sanitized test maps if the team approves publication.

