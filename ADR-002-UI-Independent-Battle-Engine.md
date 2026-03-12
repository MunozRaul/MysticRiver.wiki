# ADR-002: UI-Independent Battle Engine

## Status
Accepted (2026-03-12)

## Context
Mystic River requires deterministic and testable combat logic that should be reusable across API handling, simulations, and future clients.

Coupling battle logic to WPF or transport details would reduce testability, increase maintenance cost, and slow down team iteration, especially in a student project with limited time.

## Decision
Implement the battle engine as a standalone domain component independent from UI and transport concerns:

- Domain logic has no dependency on WPF components.
- Domain logic has no dependency on HTTP/WebSocket framework types.
- Inputs and outputs are explicit domain models and contracts.
- API and client layers orchestrate and render, but do not contain core combat rules.

## Alternatives Considered
- Place combat logic directly in API controllers/services:
  - Faster initial implementation, but poor separation and hard-to-test behavior.
- Place parts of combat logic in the WPF client:
  - Faster prototyping for UI behavior, but violates server-authoritative requirements and creates duplication risk.

## Consequences
- Positive:
  - High unit-test coverage is easier to achieve.
  - Domain logic can be reused in simulation tests and balancing tools.
  - Cleaner architecture with clearer ownership boundaries.
- Negative:
  - More upfront design effort for boundaries and interfaces.
  - Requires discipline to avoid leaking UI or transport concerns into domain code.

## Implementation Notes
- Keep battle resolution functions deterministic and side-effect controlled.
- Use contracts from `MysticRiver.Contracts` where shared DTOs are needed.
- Restrict controller responsibilities to validation, orchestration, and mapping.
- Add tests at domain level before adding UI features that depend on new combat rules.
