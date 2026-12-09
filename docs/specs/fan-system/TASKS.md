# TASKS — Fan control (see SPEC.md)

- [x] T0 Runtime learning fixes, smoothing at curve limits, steadier calibration (commit 8893809)
- [x] T1 Physical fan simulator for tests (R5) — `tests/.../Fakes/PhysicalFanBackend.cs`
- [x] T2 Zero-RPM gate: model + persistence + engine + tests (R1)
- [x] T3 Response map: calibration records it, persistence (R2, R3)
- [x] T4 RPM-true output: duty translation + tests (R2)
- [x] T5 Stop point refined in 1 % steps (R3)
- [x] T6 Fan health: degraded warning + tests (R4)
- [x] T7 UI: per-channel toggles and health text (ES/EN strings)
- [ ] T8 Exit gate: full tests, build, verify, install — done; **check on real hardware pending**
