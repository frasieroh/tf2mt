# Early Submit on uncapped Metal

Early Submit sends scene rendering to the GPU before waiting for the next Metal display buffer. The final copy follows on the same queue. With two display buffers, the Barnblitz replay averaged **170.2 presentations/s**, up from **149.8** (+13.6%). The launcher enables it for uncapped Metal. Disable it under Debug to compare. Capped, VSync and DXVK launches keep their old behavior. Script launches can opt in with TF2MT_EARLY_SUBMIT=1 and TF2MT_VSYNC=0.

## Measurements

Apple M5, 2560×1440, 60 Hz, Low preset, VSync off. Each run used the same 125 seconds of a real-time pl_barnblitz demo with the game in front. Figures are averages of the per-run measurements. These tests used the prototype before adding the launcher switch.

| Configuration | Runs | Rendered/s | Presented/s | Latency p50 / p99 / p99.9 (ms) | Presentation interval p99 / p99.9 (ms) | Gaps >25 ms per run |
|---|---:|---:|---:|---:|---:|---:|
| Original, 2 buffers | 3 | 149.8 | 149.8 | 11.32 / 24.24 / 34.52 | 19.03 / 20.87 | 8.7 |
| Early Submit, 2 buffers | 2 | 170.2 | 170.2 | 10.68 / 23.14 / 26.94 | 18.62 / 20.27 | 4.5 |
| Early Submit, 3 buffers | 2 | 187.9 | 169.1 | 10.61 / 18.98 / 23.99 | 19.22 / 21.55 | 12 |
| Mailbox, 3 ms before predicted refresh | 1 | 193.5 | 60.0 | 15.91 / 27.42 / 35.37 | 20.70 / 35.94 | 35 |
| Mailbox, immediate | 2 | 199.6 | 177.4 | 11.24 / 25.81 / 30.22 | 19.68 / 22.73 | 13.5 |

Rendered/s uses the span of frame IDs. Presented/s counts positive Metal presentedTime values. A 60 Hz panel can show only 60 complete refreshes per second. Latency runs from the previous Present releasing the game thread to Metal reporting presentation. Dropped frames have no latency sample. Pacing uses differences between consecutive presentation timestamps. These measurements cannot establish mouse-to-screen latency.

The runs were collected in separate comparison rounds. Early Submit with two buffers averaged 170.6 and 170.7 presentations/s in the subsequent rounds. The small samples and single machine limit generalization, particularly at p99.9.

## Other experiments

- Reusing command buffers on the CPU and avoiding a second command scan improved a synthetic test but did not improve replay FPS. We reverted those changes.
- Three display buffers reduced latency for presented frames, but about 10% of rendered frames never reached presentation.
- Both mailbox prototypes copied the newest completed frame into an available display buffer. Timing that selection around refresh added latency. Doing it immediately produced more long gaps. Neither prototype ships here.
- In a separate GPU trace with two buffers, the GPU had finished more than 10 ms before presentation in 180 of 181 gaps lasting 19–21 ms. The trace does not identify why presentation was delayed.

To repeat the comparison, toggle Early Submit in Debug between launches, keep uncapped Metal and the same resolution, and replay the same demo. Enable TF2MT_LATENCY_LOG=1 for latency.csv. Exclude loading and compare a matched interval with the game in focus.
