# ADR 0001: Android-first modular application

- **Status:** Proposed
- **Date:** 2026-11-29

## Context
The initial target environment is Android field controllers used with external GNSS receivers. The software must remain receiver-agnostic and its surveying logic testable outside the Android UI.

## Decision
Start with Kotlin and Android. Use modular boundaries, but introduce modules only when a real dependency boundary or testability benefit exists. Keep domain logic independent of Android APIs and receiver implementations.

## Consequences
- Android device support is prioritized for the first release.
- Domain calculations can be tested on the JVM.
- UI and hardware integrations can evolve without rewriting the surveying core.
- Desktop/iOS support is not promised by this decision.
