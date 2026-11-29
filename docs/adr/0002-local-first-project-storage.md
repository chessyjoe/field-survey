# ADR 0002: Local-first project storage

- **Status:** Proposed
- **Date:** 2026-11-29

## Context
Field work often occurs without reliable internet access. Survey data must remain available without vendor accounts, licences, or cloud services.

## Decision
Use local transactional storage as the source of truth for the initial product. Provide user-controlled export and backup outside app-private storage. Cloud synchronization is out of scope for the first release.

## Consequences
- Core project workflows work offline.
- Data integrity, migrations, and backup/restore are foundational.
- App-private storage alone is insufficient because uninstalling the app may remove it.
- Future synchronization must be designed around conflict handling and provenance, not added as an implicit replacement for local data.
