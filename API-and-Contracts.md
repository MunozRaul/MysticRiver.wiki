# API and Contracts

## Purpose
Document HTTP API endpoints and shared DTO contracts for user-to-server communication.

## Communication Split
- HTTP API: user-initiated requests from client to server (for example actions, join, ready, or session commands)
- WebSockets: server-to-client real-time updates (for example state changes, combat events, timer updates, match end)
- Backend remains the single source of truth for all game state decisions

## Contract Source
- `MysticRiver.Contracts`

## API Source
- `MysticRiver.HttpApi`

## WebSocket Event Source
- `MysticRiver.HttpApi` (real-time communication endpoint)

## Endpoint Documentation Template
Use this template per endpoint:

```md
### POST /matches/{matchId}/actions

- Purpose: Submit player action for current turn.
- Request DTO: `ActionRequestDto`
- Response DTO: `ActionAcceptedDto` (acknowledgement only)
- Validation: Player identity, turn ownership, action legality
- Errors: 400 validation error, 404 match not found, 409 invalid state transition
- Follow-up: authoritative result and updated combat state are delivered via WebSocket events
```

## WebSocket Event Documentation Template
Use this template per event:

```md
### Event: `combat.state.updated`

- Purpose: Push updated authoritative match state to connected clients.
- Payload DTO: `MatchStateUpdatedDto`
- Trigger: After successful action resolution or server-side state transition.
- Delivery: Broadcast to both players in the match session.
```

## Contract Guidelines
- Prefer explicit DTOs over unstructured payloads.
- Keep client and server synchronized through shared contracts project.
- Avoid breaking changes without migration notes.
- Keep DTO naming consistent between HTTP request/response contracts and WebSocket event payloads.
