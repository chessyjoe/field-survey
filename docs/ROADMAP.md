# Project roadmap

This roadmap is deliberately staged. Each phase should produce a testable result before the next phase expands scope.

## Phase 0 — Preparation
- [x] Establish product direction and core principles
- [x] Document proposed architecture and GNSS integration boundaries
- [x] Define initial validation safeguards
- [ ] Confirm target Android controller and receiver models
- [ ] Collect real field workflows and sample non-sensitive datasets
- [ ] Select and document the open-source licence

## Phase 1 — Application and project foundation
- [ ] Set up the minimal Android/Kotlin/Gradle project
- [ ] Add a basic build and test workflow
- [ ] Create and configure a project with an explicit CRS
- [ ] Persist manually entered points
- [ ] List and inspect saved points
- [ ] Verify close/reopen and backup/restore

## Phase 2 — GNSS connectivity
- [ ] Define receiver session and capability contracts
- [ ] Implement the first transport and documented protocol path
- [ ] Display connection and positioning quality honestly
- [ ] Capture positions with timestamps and provenance
- [ ] Test disconnect, reconnect, and interrupted sessions

## Phase 3 — Surveying operations
- [ ] Typed units, bearings, and DMS handling
- [ ] COGO and coordinate calculations
- [ ] Traverse and closure checks
- [ ] Area and geometry operations
- [ ] Independently verified calculation test cases

## Phase 4 — Field drawing and exchange
- [ ] Basic points, lines, polylines, and polygons
- [ ] Layers, selection, snapping, and annotations
- [ ] CSV import/export
- [ ] DXF import/export
- [ ] Validate round-trip and coordinate metadata behaviour

## Phase 5 — Advanced GNSS and field hardening
- [ ] Correction workflows (NTRIP/RTCM) as supported by target hardware
- [ ] Receiver-specific adapters based on documented capabilities
- [ ] Stakeout and quality monitoring
- [ ] Real-device field trials and control-point validation
- [ ] Recovery, performance, and compatibility testing

A roadmap checkbox is not a claim that a feature is implemented or validated until the corresponding code, tests, and evidence exist.
