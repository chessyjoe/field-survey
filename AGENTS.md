# Instructions for coding agents

## Before changing anything
1. Read this file and the relevant documents under `docs/`.
2. Inspect the existing code and tests before proposing edits.
3. State the specific problem, affected modules/files, assumptions, and test plan.
4. Do not perform broad refactors or create speculative modules.

## Engineering rules
- Keep the surveying domain core independent of Android UI, storage implementation, and GNSS hardware.
- Prefer small modules with real boundaries; do not create empty abstractions for hypothetical future needs.
- Preserve raw GNSS observations as immutable records. Derived positions, accepted survey points, and geometry must retain provenance.
- Never silently guess a CRS, datum, axis order, units, geoid model, or vertical reference.
- Represent unavailable quality metadata as unknown/null, never as zero or a fabricated value.
- Do not silently convert coordinate systems or mix coordinate reference systems.
- Use explicit units and types for angles, distances, coordinates, and timestamps.
- Surveying calculations require deterministic automated tests, including edge cases and known reference examples.
- No autonomous legal, cadastral, or boundary decisions. The surveyor remains responsible for professional judgement.
- Core project operations must not require an account, network connection, or vendor licence.
- Do not store the only copy of accepted field data in transient UI state.
- Handle database writes transactionally; consider interruption, low storage, process death, and device restart.
- Avoid logging sensitive project or client data.

## GNSS rules
- Separate connection transports from receiver data protocols and vendor-specific adapters.
- Do not assume NMEA alone provides all RTK, correction, raw-observation, or stakeout capabilities.
- Detect and report capabilities; do not claim a fix type or precision that the receiver has not reported.
- Preserve source messages/observations when feasible and permitted by the protocol.
- Reconnection and loss-of-correction states must be visible to the operator.

## Workflow
1. Explain the issue and proposed minimal change.
2. Make one coherent change at a time.
3. Run the narrowest relevant tests, then broader checks when appropriate.
4. Report files changed, commands run, test results, and known limitations.
5. Update documentation when behaviour or architecture changes.

## Prohibited shortcuts
- No fabricated test results.
- No silent data deletion or lossy migrations.
- No hard-coded receiver brand assumptions in the domain layer.
- No claim of survey-grade accuracy without documented validation.
- No dependency adoption without checking licence, maintenance, Android compatibility, and suitability.
