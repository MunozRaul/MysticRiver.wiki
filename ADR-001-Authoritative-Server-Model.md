# ADR-001: Authoritative Server Model

## Status
Accepted (2026-03-12)

## Context
Mystic River is a competitive 1v1 multiplayer game where fairness and reproducibility are key quality goals.

If clients are trusted to resolve combat, players could manipulate outcomes by modifying local logic or network payloads. Inconsistent client implementations could also cause state divergence between players.

As a student project, the architecture should stay simple to reason about, highly testable, and demonstrably correct.

## Decision
Adopt a fully authoritative server model:

- All game rules and validations run on the backend.
- All combat resolution is computed on the backend.
- The client is limited to presentation and user input.
- The backend is the single source of truth for match state.

## Alternatives Considered
- Client-authoritative combat logic:
  - Lower backend complexity initially, but weak security and fairness.
- Hybrid trust model (partial client-side rule execution):
  - Potentially more responsive UI, but significantly higher complexity and higher risk of desynchronization.

## Consequences
- Positive:
  - Strong anti-cheat baseline for project scope.
  - Deterministic behavior is easier to enforce and test centrally.
  - Simplifies debugging because authoritative state is stored server-side.
- Negative:
  - Backend complexity and responsibility increase.
  - Requires reliable synchronization and reconnect handling.
  - Higher dependency on backend availability during gameplay.

## Implementation Notes
- Never accept client-calculated outcomes as authoritative.
- Validate player identity, turn ownership, and action legality for each command.
- Keep server-side combat logs for traceability and debugging.
- Design client behavior around rendering server-provided state only.
