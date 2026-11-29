# Quality and validation

## Non-negotiable safeguards
- No unlabelled coordinate transformations.
- No mixing points from different CRSs without an explicit, validated transformation.
- No fabricated accuracy, fix status, correction age, or satellite metadata.
- No deletion of raw observations when a derived result is edited or rejected.
- No accepted data held only in volatile UI state.
- No claim of professional accuracy without reference testing and field review.

## Test layers
1. **Unit tests:** units, angle conversion, geometry, coordinate parsing, protocol parsing.
2. **Reference tests:** published or independently verified survey examples and known control coordinates.
3. **Persistence tests:** transactions, migrations, interrupted writes, export/import, checksums.
4. **Integration tests:** transports, receiver sessions, reconnects, correction streams.
5. **Field tests:** real devices, control points, varied conditions, operator workflow.
6. **Regression tests:** every confirmed defect gets a reproducible test where practical.

## Calculation test cases
Maintain a versioned set of known inputs and expected outputs for bearings/azimuths, DMS conversion, distances, coordinate calculations, traverse closure, area, and CRS transformations. Record conventions (bearing origin/direction, angle units, rounding, ellipsoid, projection, axis order) alongside each case.

## Release gate
Do not label a build production-ready until:
- Critical data-loss scenarios are tested.
- Backup/restore has been verified on target devices.
- Calculation results have been independently checked.
- Supported receiver combinations are documented.
- A qualified surveyor has reviewed the field workflow and limitations.
- Known limitations and unsupported cases are published.
