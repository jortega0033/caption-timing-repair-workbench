# Caption Timing Repair Workbench

Caption timeline repair for small video editing studios. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8878/ in Chrome.

    python -m caption_timing_repair_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Repair caption timelines with a checked frame-level solver and extend it through shot-aware rate conversion, multi-track timing and reproducible delivery.

**Score.** Count wrong frame sequences, repair costs and unreachable-prefix claims against independent references. Target zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Repair and prove a complete caption timeline. Match exact repair cost, tie order and the first unreachable cue on 260 exhaustive tiny tracks. The worked overlap costs one frame to fix. | 81 | [#1](https://github.com/jortega0033/caption-timing-repair-workbench/issues/1) |
| 2 | Cut and rate conversion records. Sixty synthetic edit lists preserve rational mapped spans. | 86 | [#9](https://github.com/jortega0033/caption-timing-repair-workbench/issues/9) |
| 3 | Rolling locked timing edits. Eighty incremental reruns match a cold solve. | 89 | [#10](https://github.com/jortega0033/caption-timing-repair-workbench/issues/10) |
| 4 | Multi-track cues. Fifty paired tracks match independent timing and shared-cut checks. | 92 | [#11](https://github.com/jortega0033/caption-timing-repair-workbench/issues/11) |
| 5 | Segmented long-form delivery. Sixty long synthetic timelines retain identical seam timing after export. | 90 | [#12](https://github.com/jortega0033/caption-timing-repair-workbench/issues/12) |
| 6 | Portable caption delivery bundles. Thirty bundles replay source, frames and export locally. | 88 | [#13](https://github.com/jortega0033/caption-timing-repair-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 526 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/caption-timing-repair-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
