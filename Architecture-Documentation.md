# Architecture Documentation - Mystic River

## 1. Introduction and Goals

### 1.1 Overview
Mystic River is a distributed 1v1 multiplayer strategy system with turn-based combat. Two players compete online and control one or more creatures, with defined attributes (for example hit points, initiative, and defense) and multiple abilities.

Abilities can apply different effects such as damage, healing, or temporary status changes. The application consists of a WPF desktop client and a server-side backend based on ASP.NET Core.

The central engineering focus is a robust, deterministic, and fully server-side game engine.

The server is authoritative: all game decisions are validated on the server, and all combat logic is computed on the server. The client acts as a presentation and interaction layer only.

### 1.2 Requirements Summary
Most relevant functional and non-functional requirements:

- 1v1 online combat with turn-based action flow
- Deterministic battle engine with reproducible outcomes
- Fully server-side rules validation (no trust in client logic)
- UI-independent domain logic for isolated tests and simulations
- Battle engine Api (for simulation tests and frontend communication)
- WPF client visualization limited to creature status, HP, action selection, and combat log

### 1.3 Top Quality Goals
The following goals are critical for key stakeholders:

1. Correctness and fairness (deterministic outcomes)
2. Testability and maintainability of the battle engine
3. Multiplayer synchronization safety and consistency
4. Backend reliability and robustness
5. Traceability of combat decisions and outcomes (logging)

### 1.4 Stakeholders and Architectural Expectations
| Stakeholder | Expectation |
| --- | --- |
| Players | Fair matches, anti-cheat behavior, stable sessions, understandable outcomes |
| Development team | Clear separation of concerns, testable components, fast iteration |
| Course supervisors/lecturers | Sound architecture decisions, transparent reasoning, documented trade-offs |
| DevOps/operations role | Reproducible deployment (Docker/K8s), observable and stable runtime behavior |

## 2. Constraints

### 2.1 Technical Constraints
- Technology stack is C#/.NET with ASP.NET Core (backend) and WPF (client)
- Authoritative server architecture is mandatory
- Battle engine must be implemented as a standalone, UI-independent domain component
- Existing repository split into projects (`MysticRiver.HttpApi`, `MysticRiver.Client`, `MysticRiver.Contracts`, `MysticRiver.Tests`, `MysticRiver.Domain`, maybe `MysticRiver.Infrastructure`)
- Containerization/deployment baseline already exists (Dockerfile, Kubernetes manifests)

### 2.2 Organizational Constraints
- Multi-developer student team working on a shared codebase
- Academic project context with explicit focus on architecture, testability, and DevOps
- Iterative development with architecture documentation expected throughout the project

### 2.3 Domain and Quality Constraints
- Multiplayer gameplay requires low state divergence between participants
- Security principle: no trusted game logic on the client
- Battle logic must remain independent from the UI layer
- Focus is on architecture quality and engineering discipline, not advanced graphics or animation

## 3. Context and Scope

### 3.0 Context Diagram
```mermaid
flowchart LR
  PlayerA[Player A]
  PlayerB[Player B]
  ClientA[WPF Client A]
  ClientB[WPF Client B]
  Api[Mystic River Backend\nASP.NET Core API + Battle Engine]
  Infra[(Deployment/Runtime\nDocker + Kubernetes)]

  PlayerA -->|Select actions| ClientA
  PlayerB -->|Select actions| ClientB

  ClientA <--> |HTTP: actions, state, events| Api
  ClientB <--> |HTTP: actions, state, events| Api

  Api <--> |Deploy, logs, monitoring| Infra
```

### 3.1 Business Context
The "Mystic River" system covers setup and execution of a 1v1 combat session, including rule validation, turn resolution, and winner determination.

External actors/systems:

- Player A (through desktop client)
- Player B (through desktop client)
- Optional runtime/deployment environment for hosting and monitoring

### 3.2 External Interfaces
- Client <-> Backend API:
  exchange of player actions, game state updates, combat events, and final outcomes
- Backend <-> Infrastructure (technical, optional in this section):
  deployment and operation through container/Kubernetes environments, logs, and monitoring data

### 3.3 Technical Context
- WPF client communicates with an ASP.NET Core API, using REST and Websockets
- Domain battle engine runs only on the server process
- WPF UI is intentionally limited to presentation of combat state and user action input
- Shared contracts/DTOs are defined in `MysticRiver.Contracts`

## 4. Solution Strategy

### 4.1 Core Architectural Strategy
- Separate presentation (client), application/API (HTTP API), and domain (battle engine) concerns
- Use authoritative server decisions to enforce fairness and prevent manipulation
- Keep combat domain logic fully UI-independent and executable in isolation
- Keep interface contracts explicit via a dedicated shared contracts project

### 4.2 Strategy to Achieve Quality Goals
- Determinism:
  enforce strict combat-step ordering and controlled randomness (seed strategy)
- Testability:
  keep battle logic pure and isolated for unit tests and simulation tests
- Synchronization consistency:
  maintain server-side single source of truth for all combat states
- Robustness:
  validate every action request defensively in backend logic
- Traceability:
  emit structured combat events and round/action level logs

### 4.3 Initial Technical Decisions
- Backend: ASP.NET Core Web API
- Client: WPF desktop application
- Deployment path: Docker first, Kubernetes for staging/production environments
- Documentation process: capture important decisions as ADRs (Architecture Decision Records)

### 4.4 Open Decisions for the Next Iteration
- Define matchmaking and session lifecycle management
- Finalize communication model (polling, long-polling, or SignalR real-time transport)
- Define reconnect and error-handling behavior
- Complete test strategy per layer (unit, integration, end-to-end)
