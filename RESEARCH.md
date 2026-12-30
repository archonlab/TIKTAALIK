# A day in Tiktaalik’s world

Two bodies share a clearing. What does each one see?

| First viewpoint · tick 7,265 | Second viewpoint · tick 791 |
|:---:|:---:|
| ![A body facing the camera with coloured objects scattered on the grass](images/forest-a.png) | ![Another orange body beside a stack of objects](images/forest-b.png) |

These VR Lab 57 frames were recorded about 0.27 seconds apart. The counters belong to different individuals. Each has a view of another body. Whether either recognized the other as an agent remains an open question.

| Objects on the grass · 4,800 | A visitor on the hillside · 7,272 | Across the table · 303 |
|:---:|:---:|:---:|
| ![Coloured objects and a white figure](images/clearing.png) | ![A dark animal above the figures on the slope](images/hillside.png) | ![A forearm crossing the table](images/table.png) |

| An arm near the board · 8,101 | A drawing in view · 2,135 |
|:---:|:---:|
| ![A raised arm and a green tree on the board](images/reach.png) | ![A green tree and an orange figure](images/board.png) |

The board views come from different individuals. The images alone cannot tell us who made the drawing or what it meant to the observer.

| Desktop Lab 0.8.0 · sample 15,401 | Desktop Lab 0.8.0 · sample 14,001 |
|:---:|:---:|
| ![A distant body across the room](images/room.png) | ![A body beside the table](images/near-table.png) |

All nine images are archived 256 × 256 RGB frames from the first channel of a stereo pair, exported as PNG. They show the visual input at capture, before cognitive interpretation. Desktop examples were sampled independently. These are historical research builds. The current release has a revised learning atlas.

## What experience changes

Tiktaalik associates observations with actions and their confirmed consequences. The native core retrieves past transitions, predicts possible outcomes and lets alternatives compete. Each individual can carry its history across restarts. The research question is whether experience makes those choices more effective in situations the individual has never encountered.

**Can a memory change a choice?** In a native research build we recalculated individual choices while omitting one retrieved sensorimotor record at a time. We held the other paths and random draw fixed. In 614 of 4,850 recalculations the selected action changed. The tests covered 85 memory IDs and shared many of the same decisions. Removing a record can also change the order of alternatives. This shows sensitivity to recall. To measure benefit we need to compare what happens after each choice.

**Can it go around an obstacle?** In 16 Desktop trials, one experienced copy passed the barrier on a familiar layout. No trial ended with the required hand contact after passage. When we extended the barrier and moved the object, neither group completed the passage. We have yet to demonstrate a reliable detour skill. The next test should vary one feature at a time, match physical time and repeat with independently raised individuals.

## How fast does it think?

We reviewed 11 timing runs with different schedules. Here is one 57.1-second Desktop run with full scenario search, two organisms sharing a world and a GTX 1650. Rates use elapsed computer time.

| Metric | A | B |
|---|---:|---:|
| Processed observations per second | 28.08 | 28.05 |
| Decisions per second | 5.16 | 4.32 |
| Median decision latency | 153 ms | 158 ms |
| 95th percentile | 214 ms | 220 ms |

The world advanced 55.5 simulated seconds. A second two-body test over 78 real seconds recorded 5.05 and 3.27 decisions per second. These are historical Desktop measurements, not Quest benchmarks. Our targets are sustained 10, then 15, eventually 30 decisions per real second while keeping learning, sensory detail and access to competing memories intact.

## What comes next

- **Architecture.** Test whether an individual can use a place it can no longer see, revise an outdated prediction and recover a useful older one when conditions return. Compare matched copies with and without access to particular memories.
- **Consciousness.** Can the system distinguish changes caused by its own actions from changes imposed by the world? Replay the same sensory sequence with and without control, then test predictions on new events. Even a positive result would establish a functional distinction. Subjective experience remains unverified.
- **Physical robots.** Keep the cognitive core and replace the simulated body interface with cameras, microphones, joint sensors, touch and motor feedback. Start with a stationary, force-limited rig, independent emergency stop and supervised trials. Compare a transferred individual with a newborn on the same hardware. How much experience survives a different body and different delays? Physical transfer is a goal, not a demonstrated capability.
