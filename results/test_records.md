# Host-Side Offline Planning Test Records

## Test Scope

- Test maps: 9 custom maps
- Map size: `12 x 16`
- Runs: 5 independent runs per map
- Recorded outcome: all runs completed
- Environment: host-side offline planning tests
- Host hardware: TODO

## Recorded Planning Time

| Task stage | Number of maps | Runs per map | Maximum recorded time |
| --- | ---: | ---: | ---: |
| Stage 1 | 3 | 5 | 2 ms |
| Stage 2 | 3 | 5 | 13 ms |
| Stage 3 | 3 | 5 | 22 ms |

## Route-Length Comparison

For the three Stage 2 maps, the recorded total route length changed as follows:

| Version | Total grid steps |
| --- | ---: |
| Earlier greedy workflow | 212 |
| Updated workflow | 203 |

The recorded decrease was 9 grid steps, approximately 4.2%. Across all nine maps, the recorded net change was a reduction of one grid step; the Stage 3 workflow did not show the same route-length improvement.

## Interpretation Limit

**These results are host-side offline tests and not competition field scores.** They do not establish RT1064 on-board execution time, vehicle travel time, or field reliability. Any future board-side measurements must record the hardware, firmware version, clock/settings, map set, and timing method separately.

## TODO

- Add host machine specifications.
- Add approved per-map records or sanitized test-map files.
- Add RT1064 on-board timing as a separate table.
- Add physical vehicle test conditions and repeatability records.

