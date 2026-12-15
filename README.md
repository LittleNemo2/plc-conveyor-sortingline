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

  ## Phase 3 — Part counting and batch complete

| Tag | Address | Description |
|---|---|---|
| `PE_PartPresent` | %IX0.4 | Photo-eye, TRUE = part blocking beam |
| `LT_BatchDone` | %QX0.4 | Amber pilot light, batch complete |
| `CNT_Total` | internal (INT) | Total parts counted |
| `BATCH_SIZE` | internal (INT) | Batch preset, 24 |
| `CTU_Total` | CTU instance | Part counter |

**Rung 6:** `PE_PartPresent` (rising-edge contact) → `CTU_Total.CU`.
`R` = `PB_Reset`, `PV` = `BATCH_SIZE`, `CV` → `CNT_Total`, `Q` → `LT_BatchDone`.

**Rung 1 (updated):**
`MTR_Conveyor := (↑PB_Start OR MTR_Conveyor) AND PB_Stop AND PB_EStop AND NOT FLT_EStop AND NOT LT_BatchDone`

- **One-shot on the photo-eye:** one part = one count, no matter how long it
  blocks the beam.
- **Batch complete stops the line:** at 24 parts the done bit opens the motor rung.
  Reset clears the count; Start begins the next batch.
- **One-shot on Start:** fixes the Phase 2 finding. A held or stuck Start button
  can no longer restart the line the moment a fault is reset — it needs a fresh press.

### Verified in simulation
| Test | Result |
|---|---|
| Photo-eye held blocked for several seconds | Count = 1 (one-shot works) |
| 24th part | Batch light on, motor stops |
| Start pressed at batch complete | Motor stays off |
| Reset | Count = 0, batch light off, motor stays off |
| Start held in while E-stop fault is reset | Fault clears, **motor stays off** |
| Start released and pressed again | Motor runs |

![One part, one count](docs/images/phase3-one-part-one-count.png)
![Batch complete stops the line](docs/images/phase3-batch-complete-stops-line.png)
![Batch done blocks Start](docs/images/phase3-batch-blocks-start.png)
![Held Start cannot restart after reset](docs/images/phase3-held-start-no-restart.png)


## Phase 4 — Reject detection and timed pusher

| Tag | Address | Description |
|---|---|---|
| `SEN_Reject` | %IX0.5 | Reject sensor, TRUE = bad part |
| `SOL_Pusher` | %QX0.1 | Reject pusher cylinder solenoid |
| `FLG_RejectPending` | internal | Bad part in transit to pusher |
| `T_TRAVEL` | TIME, T#2s | Travel time, sensor to pusher |
| `T_PUSH` | TIME, T#500ms | Pusher extend time |
| `CNT_Reject` / `CNT_Good` | INT | Reject count / good count |
| `TON_Travel`, `TP_Pusher`, `CTU_Reject` | FB instances | Travel timer, pusher pulse, reject counter |

**Rung 7:** ↑`SEN_Reject` AND `MTR_Conveyor` → **Set** `FLG_RejectPending`

**Rung 8:** `FLG_RejectPending` → `TON_Travel` (2 s) → `TP_Pusher` (0.5 s) → NOT `FLT_EStop` → `SOL_Pusher`

**Rung 9:** `TON_Travel.Q` → **Reset** `FLG_RejectPending`

**Rung 10:** ↑`SOL_Pusher` → `CTU_Reject` → `CNT_Reject`

**Rung 11:** `SUB(CNT_Total, CNT_Reject)` → `CNT_Good`

- **TON** waits for the part to travel from the sensor to the pusher.
- **TP** fires the pusher for a fixed 0.5 s, even though its trigger lasts one scan.
- Rejects are counted from the **pusher stroke**, not the sensor — count what
  actually happened, not what was intended.
- Rejects are ignored while the belt is stopped (the part isn't traveling).
- Any fault cuts the pusher immediately via `FLT_EStop`.

### Verified in simulation
| Test | Result |
|---|---|
| Reject sensor trips while running | Flag set, TON times 2 s, TP fires pusher 0.5 s, flag clears |
| Two rejects, four parts | Reject = 2, Good = 2 (Total − Reject) |

![Reject and good counts](docs/images/phase4-reject-and-good-counts.png)

### Findings during testing
- **Good count can go negative.** If a reject is counted without its part passing
  the photo-eye (sensor failure), Good = Total − Reject goes below zero. A
  production version would clamp at 0 or flag the mismatch as a sensor fault.
- **One part in transit at a time.** A second bad part arriving within the 2 s
  travel window would be missed. Production lines use a shift register or FIFO
  to track each part's position.
- **Forced bits again.** Forcing an internal flag froze the sequence until the
  force was released — forces are for field inputs only.