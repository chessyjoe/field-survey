# Field Survey

**A free, open-source, receiver-agnostic field surveying application for Android.**

Field Survey is being developed as a professional field tool for surveyors. It is designed around reliable local project data, transparent coordinate handling, and support for multiple GNSS receivers and connection methods.

> **Status: Early preparation / architecture stage.** This software is not yet validated for professional or legal boundary work. Do not use it as the sole basis for cadastral, boundary, or other high-consequence surveying decisions.

## Product principles

- Free and open source; no per-device licence or mandatory account.
- Offline-first: core field workflows must work without internet access.
- Receiver-agnostic: integrate through documented transports and protocol adapters, not brand-specific assumptions.
- Data integrity first: preserve raw observations and make derived results traceable.
- Explicit geodesy: coordinates always carry their CRS, datum, units, axis order, and relevant vertical reference.
- Surveyor-led: the software supports decisions; it does not make legal boundary decisions.
- Modular and testable: surveying logic must not depend on Android UI or a particular receiver.

## Initial target workflow

1. Create a project and explicitly configure its coordinate reference system.
2. Connect a supported GNSS receiver.
3. Inspect receiver status and capture survey points.
4. Create and edit basic field geometry.
5. Run supported calculations with visible inputs and results.
6. Export project data (initial targets: CSV and DXF).
7. Close, reopen, back up, and restore the project without data loss.

## Development environment

- Windows
- Visual Studio Code
- Android SDK / Android command-line tools
- Kotlin and Gradle (Android build tooling)

Android Studio may still be useful for SDK management, emulator setup, and debugging even if VS Code is the primary editor.

## Repository map

- `AGENTS.md` — instructions for coding agents and contributors
- `docs/product/` — product scope and requirements
- `docs/architecture/` — architecture principles and module boundaries
- `docs/gnss/` — receiver integration strategy
- `docs/quality/` — validation and quality requirements
- `docs/adr/` — architecture decision records

## Build status

The repository is currently being prepared. No production-ready application or validated GNSS integration is claimed yet. Implementation will begin with a small, testable foundation rather than scaffolding every planned module at once.

## Contributing

Read [AGENTS.md](AGENTS.md) and the documentation before proposing implementation changes. Keep pull requests focused, document important decisions, and include tests for calculations and data transformations.

## License

A licence has not yet been selected. Until a licence file is added, do not assume that the repository's public visibility grants permission to reuse, modify, or redistribute its contents. A permissive open-source licence will be selected before the first public code release.
