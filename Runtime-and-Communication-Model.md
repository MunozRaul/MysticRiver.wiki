# Runtime and Communication Model

## Current Direction
Mystic River uses a hybrid communication model:
- HTTP API for user-to-server commands
- WebSockets for real-time server-to-client updates

The backend remains the single source of truth.

## Transport Decision
1. Player command submission: HTTP API
2. Real-time state and event delivery: WebSockets
3. Reconnect synchronization: explicit state resync flow on reconnect

## Why This Model
- Keeps user command handling explicit, traceable, and easy to validate through API endpoints.
- Reduces latency for combat events and state updates via push-based communication.
- Fits deterministic server-authoritative flow where the server publishes one canonical state.

## Runtime Sequence (Conceptual)
1. Client submits action via HTTP API.
2. Backend validates request and session context.
3. Backend resolves deterministic combat step.
4. Backend publishes updated state and combat events via WebSocket.
5. Client renders state and combat log from incoming WebSocket messages.

## Open Work
- Capture finalized transport decision in ADR-003.
- Define WebSocket reconnect semantics and stale-action handling.
- Document timeout, retry, and idempotency rules for both API commands and event delivery.
