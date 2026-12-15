# PLC Conveyor Sorting Line — OpenPLC

A simulated packaging conveyor programmed in IEC 61131-3 ladder logic with
OpenPLC Editor v4. Built to demonstrate core industrial controls skills:
motor control, safety interlocks, counting, timing, and fault handling.

## Status
- [x] Phase 0 — Setup: first input → output rung, verified in simulator
- [ ] Phase 1 — Motor start/stop with seal-in
- [ ] Phase 2 — Latching E-stop and fault reset
- [ ] Phase 3 — Photo-eye part counting
- [ ] Phase 4 — Reject detection and timed pusher
- [ ] Phase 5 — Jam detection and alarm
- [ ] Phase 6 — Documentation and final test

## Phase 0
![First rung energized in simulator](docs/images/phase0-first-rung.png)

`PB_Start` (%IX0.0) drives `LT_Running` (%QX0.0). Forced in the debugger
to verify the scan cycle reads the input and writes the output.