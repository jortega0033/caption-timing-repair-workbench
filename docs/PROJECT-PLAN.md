# Caption Timing Repair Workbench

Phase 1 of [the program](https://github.com/jortega0033/caption-timing-repair-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Keep captions readable after edits | Choose legal spans respecting length, gap, shot boundaries and manual locks | The worked track fixes an overlap for one frame of cost |
| Find which lock makes repair impossible | Return the first cue with no reachable timings and the input constraints involved | The independent checker agrees with the unreachable level |
| Deliver the checked timing | Export a repaired SRT and exact frame report from the saved plan | The same outputs reopen offline |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite saves immutable source revisions and checked results with a versioned export.

Phase 1 edits a single local SRT track of up to 640 cues. Enter shot cuts and proposed offsets locally. The workbench uses 24, 25 or 30000/1001 frames per second. It needs no video decoding or speech service.

### Core method

1. Parse local SRT blocks while preserving cue IDs and text. Convert timestamps to rational frame positions and snap to the nearest frame with halves rounded upward. Keep original millisecond offsets for the revision report.
2. Enumerate permitted start and end frames within at most six frames of the snapped anchors. Enforce per-cue duration bounds and pins. Half-open intervals may touch a cut boundary but cannot straddle a hard cut. Assign an integer move cost from the start and end frame changes.
3. Treat each cue as a layer of candidate spans. An edge exists if the next span starts at least the declared gap beyond the earlier end. Compute minimum previous cost by sweeping end frames in sorted order. Keep the lexicographically earliest sequence of frame pairs for exact ties.
4. Verify saved timing and cost with separate span checks. Compute tiny optima by enumerating the whole product. When a layer cannot be reached, an independent forward pass must agree on the first empty reachable set. Export start and end frames to nearest integer milliseconds and reimport to check exact frame round-trip.

### Data contracts

- A cut is a frame index. A cue keeps a stable key, original timestamp range, text and optional endpoint pins. The track sets the rational frame rate and bounds.
- A result includes ordered repaired frames, per-cue source movement, total move cost and source hash. An infeasible result retains the first unreachable cue and its admissibility restrictions.
- SRT export preserves cue order and text. Export uses stable cue numbering. The proof report preserves source IDs and exact frames.

### Local workflow and failure boundaries

Open the three-cue overlap, inspect the one-frame repair and export the checked captions. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. CT-Tiny starts with [0,4), [3,7), [7,10). Cues 1 and 3 are pinned. Cue 2 may move each endpoint by at most one frame, must span at least three frames and the gap is zero. The only legal middle span is [4,7). Total absolute movement is one frame.
2. Lock cue 2 start to frame 3. It remains a valid span in isolation but the first unreachable layer is cue 2. At 30000/1001 frames per second, frame 30 encodes to 1001 ms and must round-trip to 30.
3. CT-Large uses 640 copies of one six-frame cue in consecutive blocks spaced ten frames apart. In block i the source is [10i+2,10i+8) and the start pin is 10i+3. Use a five-frame duration minimum and at most one frame of endpoint change. The first minimum is [3,8) and the total cost is 640 frames. Record input hash and elapsed time.

Match exact repair cost, tie order and the first unreachable cue on 260 exhaustive tiny tracks. The worked overlap costs one frame to fix.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/caption-timing-repair-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match exact repair cost, tie order and the first unreachable cue on 260 exhaustive tiny tracks. The worked overlap costs one frame to fix.
2. Finish the pinned 640-cue track at 640 frames of movement within 45 seconds on a recorded CPU. Preserve text and pass the exact frame round-trip check.
3. Save the worked track in offline Chrome and export the same SRT and frame report after restart.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 CT-01 Read caption cues and exact frame rates | The current scaffold | 13 |
| 2 | #3 CT-02 Build exact candidate spans | #2 CT-01 | 13 |
| 3 | #4 CT-03 Find the minimum movement for the whole track | #3 CT-02 | 15 |
| 4 | #5 CT-04 Check timing with a separate tiny oracle | #2 CT-01 | 14 |
| 5 | #6 CT-05 Build timing and shot review | #4 CT-03, #5 CT-04 | 13 |
| 6 | #7 CT-06 Save and export checked schedules | #5 CT-04, #6 CT-05 | 13 |

CT-02 and CT-04 start from the contracts in CT-01. CT-03 uses the candidates from CT-02 and is checked with CT-04.
