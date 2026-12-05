# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `caption_timing_repair_workbench/server.py` | CT-01 | Loopback entry point and static resource allowlist. |
| `caption_timing_repair_workbench/contracts.py` | CT-01 | Read caption cues and exact frame rates. |
| `caption_timing_repair_workbench/candidates.py` | CT-02 | Build exact candidate spans. |
| `caption_timing_repair_workbench/repair.py` | CT-03 | Find the minimum movement for the whole track. |
| `caption_timing_repair_workbench/reference.py` | CT-04 | Check timing with a separate tiny oracle. |
| `caption_timing_repair_workbench/browser.py` | CT-05 | Build timing and shot review. |
| `caption_timing_repair_workbench/verification.py` | CT-06 | Save and export checked schedules. |

The parser and rational clock expose pure values. The repair graph and direct reference read the same source contract and calculate their results independently.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
