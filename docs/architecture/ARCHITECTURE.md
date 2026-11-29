# Architecture — Field Survey

**Status:** Proposed architecture v0.1; validate before implementation.

## Core design

Use a modular Android application with a domain core that can be tested independently of Android UI and receiver hardware.

Conceptual dependency direction:

`Android UI → application/use cases → domain core`

Infrastructure adapters (database, file archive, GNSS transports, protocol parsers) implement interfaces consumed by application/domain layers. The domain layer must not depend on Android framework classes.

## Initial technology direction
- Kotlin
- Android SDK
- Jetpack Compose for Android UI
- Gradle Kotlin DSL
- Room / SQLite for transactional local persistence
- Android Storage Access Framework for user-controlled import/export and backup destinations
- WorkManager only for deferrable background work, not as a substitute for immediate durable capture

Evaluate geospatial libraries such as PROJ and GNSS libraries such as RTKLIB only after reviewing licence compatibility, Android build support, API surface, and actual requirements. They are candidates, not adopted dependencies.

## Suggested boundaries (introduce incrementally)
- `app`: application composition and Android entry points
- `core:model`: domain entities and identifiers
- `core:units`: typed units and conversions
- `core:geometry`: points, lines, polylines, polygons
- `core:geodesy`: CRS metadata and coordinate transformations
- `core:survey`: surveying operations and calculation contracts
- `data:room`: local database implementation and migrations
- `data:archive`: project export/import and integrity checks
- `gnss:api`: receiver/session/capability contracts
- `gnss:transport-*`: Bluetooth, USB serial, or network transports as required
- `gnss:protocol-*`: protocol parsing such as NMEA/RTCM
- `feature:*`: user-facing workflows, added when needed

Do not create all modules immediately. Start with the smallest buildable application and one vertical slice.

## Data integrity
- Persist capture events and accepted data through transactional operations.
- Keep raw observations distinct from computed solutions and surveyor-accepted points.
- Preserve provenance: source receiver/session, timestamp, method, transformation, and operator action where available.
- Use schema migrations and test upgrades from previous database versions.
- Export a consistent project snapshot with a versioned manifest and integrity checks.
- Provide an explicit backup path outside app-private storage; uninstalling an Android app can remove its private data.

## Coordinate reference systems
A coordinate is not just a pair/triple of numbers. Store CRS identity and definition, datum, axis order, units, coordinate epoch where relevant, and vertical reference/geoid context when available. Never infer a local grid or apply an unrecorded transformation.

## First vertical slice
1. Create a project.
2. Store manually entered points with explicit CRS metadata.
3. List and inspect saved points.
4. Close and reopen the project.
5. Export and re-import a project backup.
6. Verify persistence and integrity with automated tests.

Only after this slice is reliable should receiver connectivity be added.
