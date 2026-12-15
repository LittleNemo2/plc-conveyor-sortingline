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

## Phase 2 — E-stop and fault latch

| Tag | Address | Description |
|---|---|---|
| `PB_EStop` | %IX0.2 | E-stop, NC (TRUE = healthy) |
| `PB_Reset` | %IX0.3 | Fault reset pushbutton, NO |
| `LT_Alarm` | %QX0.3 | Red pilot light, fault |
| `FLT_EStop` | internal | E-stop fault latch |

**Rung 1 (updated):**
`MTR_Conveyor := (PB_Start OR MTR_Conveyor) AND PB_Stop AND PB_EStop AND NOT FLT_EStop`
- `PB_EStop` drops the motor on the same scan the E-stop is pressed.
- `FLT_EStop` keeps the motor blocked after the E-stop is released, until Reset.

**Rung 3:** E-stop pressed → **Set** `FLT_EStop`
**Rung 4:** Reset AND E-stop released → **Reset** `FLT_EStop`
**Rung 5:** `FLT_EStop` → `LT_Alarm`

Recovery sequence: release E-stop → press Reset → press Start. No automatic restart.

> In a real panel the E-stop is hardwired through a safety relay or safety PLC
> that removes power independently of this program. The standard PLC logic here
> monitors the E-stop, latches the fault, and enforces the reset/restart sequence.

### Verified in simulation
| Test | Result |
|---|---|
| Power-up with E-stop unhealthy | Fault latches, alarm on |
| Start pressed while faulted | Motor stays off |
| E-stop pressed while running | Motor off immediately, fault latched |
| Reset while E-stop still held | Ignored, fault stays latched |
| E-stop released, Reset pressed | Fault clears, motor stays off |
| Start pressed after reset | Motor runs |

![Start blocked by fault latch](docs/images/phase2-fault-blocks-start.png)
![Reset ignored while E-stop held](docs/images/phase2-reset-blocked-while-estop-held.png)
![Reset clears fault after E-stop released](docs/images/phase2-reset-clears-fault.png)

### Findings during testing
- **Forced bits override logic.** Twice, a rung was solved correctly but an output
  wouldn't change because the bit was forced in the debugger. First check when
  logic looks right but the output won't follow: is anything forced?
- **Held Start + Reset = restart.** If Start is held in while the fault is reset,
  the motor starts immediately. Planned fix in Phase 3: trigger Start on its
  rising edge (one-shot) so it needs a fresh press.