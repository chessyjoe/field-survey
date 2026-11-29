# Product requirements — Field Survey

**Status:** Draft v0.1  
**Platform:** Android first  
**Distribution:** Free and open source  
**Primary users:** Professional land surveyors and field crews

## Problem

Field surveying workflows depend on field controllers, GNSS receivers, and proprietary applications. Field Survey aims to provide a dependable, transparent alternative with reliable project storage, receiver interoperability, and practical surveying tools.

The application must not be tied to one receiver brand or to a paid device activation model.

## Product goals
1. Capture, organize, and preserve field survey data reliably.
2. Support multiple GNSS receivers through transport and protocol adapters.
3. Provide essential field geometry and surveying calculations.
4. Make coordinate reference systems and measurement quality explicit.
5. Import and export common field formats without hiding transformations or data loss.

## Non-goals for the first release
- Replacing full desktop CAD or GIS systems.
- Automatically determining legal boundaries or ownership.
- Cloud accounts, team collaboration, or mandatory synchronization.
- Supporting every receiver and proprietary protocol immediately.
- Claiming survey-grade accuracy before independent validation.

## MVP acceptance workflow
- Create a named project and configure its CRS explicitly.
- Save, close, reopen, export, and restore a project.
- Manually create and edit points before GNSS support is complete.
- Connect at least one receiver through a documented transport/protocol path.
- Display connection and positioning quality honestly.
- Capture points with timestamps, metadata, and provenance.
- Create basic lines/polylines and calculate supported geometry.
- Export point data to CSV and geometry to DXF.
- Demonstrate recovery after app interruption without losing committed data.

## Quality attributes
- Offline-first operation.
- Transactional and recoverable storage.
- Deterministic calculations with reference tests.
- Explicit CRS and unit handling.
- Clear errors and operator-visible device state.
- Accessible, readable UI suitable for field conditions.
- No mandatory telemetry or account.

## Product decisions still requiring validation
- Exact controller models and Android versions.
- First receiver models and supported connection methods.
- Priority field workflows with practising surveyors.
- Initial CRS/coordinate systems and local grid requirements.
- Import/export formats used by target survey teams.
- Open-source licence selection.
