# SPEC — Fan control: calibration, zero-RPM and RPM-true curves

Status: in progress · Branch: `fix/fan-learning-calibration`

## Goal

Make VortiLuma's fan control smoother, quieter and more trustworthy than the two references
users compare it with:

- **FanControl** (Rem0o): rich curve types, start/stop percentages, but no RPM-true output and
  no health tracking.
- **SignalRGB**: per-fan *Start %* / *Stall %* with a zero-RPM gate, explicit auto-detection,
  two-point curves with a curvature exponent (VortiLuma's quiet/balanced presets already use
  the same shapes).

## Requirements

### R1 — Zero-RPM gate (per channel, opt-in)
- A channel may allow its fan to stop (`AllowZeroRpm`). Never for pumps or graphics cards
  (their driver owns zero-RPM), and off by default.
- While the requested duty is below the channel's **stop** point the output is **0 %**.
- The fan starts again only once the request reaches the **start** point, and then runs at
  least at the start point (no kick-and-drop).
- The gate has hysteresis: requests between stop and start keep the current state.
- Without the gate, behaviour is unchanged: requests below stop are lifted to stop.

### R2 — RPM-true output (per channel, opt-in)
- Calibration records the fan's response: settled RPM for each measured duty.
- A channel with a response map may enable `RpmTrueOutput`: the curve's percentage is then a
  share of the fan's **maximum RPM** (50 % = half the measured top speed) and is translated
  to the duty that produces it, by monotonic interpolation of the map.
- Without a valid map (fewer than 3 points or not increasing) the option has no effect.

### R3 — Finer calibration
- After the 5 % sweep finds the stall, the stop point is refined in 1 % steps.
- Calibration stores the response map (R2) with the thresholds.
- Start is always ≥ stop + 5 % (already enforced).

### R4 — Fan health
- With a response map, a spinning fan whose RPM stays below 70 % of the expected RPM for its
  duty for 30 s of control time raises a **degraded** warning (worn bearing, blocked intake,
  wrong header). It clears once the fan is back above 80 % for 10 s.
- A warning never changes thresholds or curves.

### R5 — Realistic test bench
- A simulated fan with inertia, start/stall hysteresis, a non-linear RPM response and an
  optional tachometer lag drives the tests for R1–R4.

## Non-goals (this iteration)
- New curve types (temperature-delta / water-air curves) — tracked in ROADMAP.
- UI redesign: only the new per-channel toggles and the health text are exposed.

## Safety invariants (must stay true)
- Pumps never stop and keep their floor.
- Thermal emergency and panic still force 100 %.
- Graphics cards stop only through their own driver.
- A lost sensor still reads as hot.

## Exit gate
- All tests green (`dotnet test`), solution builds, strict + Zero-Leak verification green.
- Installed build checked on real hardware: calibration completes, curves behave, no surges.
