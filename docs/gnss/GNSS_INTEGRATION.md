# GNSS integration strategy

**Status:** Draft v0.1

## Receiver-agnostic approach

Do not bind the product to UniStrong or any other receiver manufacturer. The current receiver/controller combination is a test environment, not the architecture.

Separate three concerns:

1. **Transport:** Bluetooth Classic, BLE, USB serial/OTG, TCP/UDP, or Android location where appropriate.
2. **Protocol:** NMEA, RTCM, NTRIP client/server workflows, RINEX, and documented vendor protocols.
3. **Adapter/capabilities:** receiver-specific behaviour exposed through a stable application contract.

Not every receiver supports every capability. Query or configure capabilities and expose unsupported operations clearly.

## Normalized session data

A position solution should carry, where available:
- Observation/solution timestamp and source clock context
- Coordinates and explicit CRS
- Fix type as reported or reliably decoded
- Satellite count and constellation details
- Estimated horizontal/vertical accuracy
- Correction age and correction source/status
- Antenna height/type/reference point
- Receiver identity, firmware, connection, and session identifiers
- Quality flags and original source references

Missing metadata remains unknown. Do not infer RTK fixed status or precision merely because coordinates are present.

## Initial implementation sequence
1. Define transport and receiver-session contracts.
2. Implement a parser for a documented protocol (NMEA as an initial positioning/status path).
3. Add connection lifecycle, timeout, reconnect, and operator-visible status.
4. Capture and persist a position with full provenance.
5. Add correction workflows (e.g. NTRIP/RTCM) after validating the target receiver path.
6. Evaluate raw observation and RINEX support separately.

## Field validation
Test with real receiver/controller combinations, known control points, varying sky visibility, correction loss, reconnects, and app interruption. Record device, firmware, protocol, configuration, reference method, and observed results.

A protocol parser passing unit tests does not establish receiver interoperability or survey-grade accuracy.
