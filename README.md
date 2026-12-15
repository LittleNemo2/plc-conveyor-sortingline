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

## Phase 1 — Motor control with seal-in

| Tag | Address | Description |
|---|---|---|
| `PB_Start` | %IX0.0 | Start pushbutton, NO |
| `PB_Stop` | %IX0.1 | Stop pushbutton, NC (TRUE = not pressed) |
| `MTR_Conveyor` | %QX0.0 | Conveyor motor contactor |
| `LT_Running` | %QX0.2 | Green pilot light, line running |

**Rung 1:** `MTR_Conveyor := (PB_Start OR MTR_Conveyor) AND PB_Stop`
The motor's own contact in parallel with Start seals the circuit in. Stop is
in series with both paths, so it always wins.

**Why Stop is wired NC:** a cut wire or loose terminal reads the same as a
pressed Stop, so a wiring failure stops the machine instead of silently
disabling the Stop button. In the ladder it's an NO contact, because the
healthy input is TRUE.

**Rung 2:** `MTR_Conveyor` drives `LT_Running`.

### Verified in simulation
| # | Test | Result |
|---|---|---|
| 1 | Power-up | Motor off, no auto-start |
| 2 | Stop healthy, no Start | Motor stays off |
| 3 | Press Start | Motor on |
| 4 | Release Start | Motor stays on (seal-in) |
| 5 | Press Stop | Motor off |
| 6 | Release Stop | Motor stays off, no auto-restart |
| 7 | Start + Stop together | Motor off (stop-dominant) |

![Seal-in holding after Start released](docs/images/phase1-test4-seal-in.png)