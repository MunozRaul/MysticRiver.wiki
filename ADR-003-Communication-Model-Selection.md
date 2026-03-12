# ADR-003: Communication Model Selection

## Status
Accepted (2026-03-12)

## Context
Mystic River requires low-latency multiplayer updates while keeping game decisions secure, deterministic, and easy to validate.

Pure request-response communication would make real-time updates inefficient. Pure WebSocket communication for everything would make command semantics, validation boundaries, and auditability less explicit.

The project needs a model that is practical for a student team, testable, and clear to document.

## Decision
Use a hybrid communication model:

- HTTP API for user-to-server commands (for example: join, ready, submit action)
- WebSockets for server-to-client real-time updates (for example: state updates, combat events, match end)

The backend remains authoritative and is the single source of truth for combat state.

## Alternatives Considered
- Polling for updates:
  - Simple to implement, but introduces unnecessary latency and network overhead.
- Long-polling:
  - Better than polling for update latency, but more complex and still less suitable for high-frequency event flow.
- WebSockets for both commands and updates:
  - Possible, but less explicit command boundaries and harder to align with API-centric validation and documentation.

## Consequences
- Positive:
  - Clear separation of responsibilities between command handling and event delivery.
  - Better user experience through push-based real-time updates.
  - Easier endpoint validation, tracing, and contract documentation for player actions.
- Negative:
  - Two transport paths must be implemented, tested, and monitored.
  - Reconnect and resynchronization logic becomes mandatory and must be well-defined.

## Implementation Notes
- API responses for commands should confirm acceptance/rejection only.
- Authoritative combat results are distributed via WebSocket events.
- On reconnect, clients must request or receive a full state resynchronization.
- DTO contracts for HTTP and WebSocket payloads should remain in `MysticRiver.Contracts` where possible.
