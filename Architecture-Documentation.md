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

### 3.4 Competitor analysis
Mystic River is positioned in a space where fairness, synchronization correctness, and deterministic turn resolution are more important than visual complexity. Competitor architectures show a clear pattern: successful online turn-based platforms centralize rule enforcement on the server, keep clients thin, and invest in operational fairness controls and event-level traceability.

Pokemon Showdown is a strong benchmark for deterministic battle simulation and explicit client-server protocol boundaries. Its simulator/server/protocol split supports Mystic River's decision to keep battle logic server-side and UI-independent. Lichess is a strong benchmark for runtime architecture and scale-oriented separation of concerns, especially with a dedicated WebSocket service and modular backend ecosystem. Chess.com is a useful benchmark for anti-cheat operations and policy clarity, showing that fairness in competitive online play depends on both technical enforcement and explicit governance. boardgame.io is not a direct product competitor, but it is a useful technical comparator for turn-based multiplayer architecture, especially around synchronized state, action logs, and clear turn and phase modeling.

Updated comparison table:

| Dimension | Pokemon Showdown | Lichess | Chess.com | boardgame.io | Mystic River Position |
| --- | --- | --- | --- | --- | --- |
| Authority model | Server-side battle simulation and validation | Server-authoritative game services | Centralized fair-play enforcement and platform control | Server-synced turn engine model | Fully authoritative backend; client not trusted for rules |
| Determinism / ordering | Deterministic rule processing in battle simulator | Strict rules and move ordering in online matches | Outcome integrity backed by fair-play operations | Move-based deterministic state transitions | Deterministic resolution pipeline with seed strategy |
| Client role | Thin client, protocol-driven updates | Thin clients over API/WebSocket services | Client UX over centrally controlled platform logic | View-layer agnostic clients over shared state | WPF client limited to presentation and action input |
| Sync model | Real-time protocol updates | Dedicated WebSocket traffic service | Real-time online gameplay platform | Realtime state sync across clients | REST plus planned real-time channel (SignalR/WebSocket) |
| Fairness / anti-cheat operations | Strong server control of battle rules | Strong centralized server control | Explicit anti-cheat policies, detection, and operations | Primarily technical engine support, not policy enforcement | Server validation baseline; policy-level controls still to define |
| Traceability / logs | Protocol and battle message model | Event and service-oriented backend architecture | Operational evidence and fairness workflows | Built-in game logs and state history concepts | Structured combat logs and round/action event trail |
| Session resilience | Mature long-running online battle platform | Mature game/session infrastructure | Mature live-play operations | Lobby/match lifecycle support at framework level | Reconnect/session recovery is a key open gap |
| Engine isolation | Distinct simulator and server concerns | Separated services and rules modules | Platform operations separated from client apps | Rules/state engine separated from UI layer | Standalone server-side domain battle engine |

Across competitors, the common architecture baseline is an authoritative backend, deterministic or strictly ordered rule execution, and real-time synchronization channels (WebSocket/SignalR-style). For Mystic River, this confirms the current direction as correct. The main gap versus mature systems is reconnect/session recovery behavior, plus operationalized fairness controls and richer observability. Therefore, the next architecture priorities should be formal session lifecycle and reconnect semantics, combat state versioning to prevent stale actions, and structured event logs that support both debugging and fairness explanations.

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

### 4.5 Domain Model
 
 ```mermaid
 classDiagram
     %% ─── DOMAIN LAYER ───────────────────────────────────────────
     class Battle {
         +Creature Creature1
         +Creature Creature2
         +bool IsOver
         +ExecuteAction(attacker, target, damage)
         +ExecuteTurn(Move a, Move b) TurnResult
         +TryGetResult() BattleResult?
     }
 
     class Creature {
         +string Name
         +int MaxHp
         +int CurrentHp
         +int MaxMana
         +int CurrentMana
         +int Initiative
         +int EffectiveInitiative
         +int PhysicalResistance
         +int MagicalResistance
         +int CurrentShield
         +StatusEffect Status
         +CrowdControlKind CrowdControl
         +int CrowdControlTurnsRemaining
         +bool IsDead
         +bool IsStunned
         +bool IsCrowdControlSilenced
         +TakeDamage(amount, DamageKind)
         +Heal(amount)
         +TryConsumeMana(amount) bool
         +RestoreMana(amount)
         +ApplyShield(amount)
         +ApplyStatus(StatusEffect)
         +ApplyCrowdControl(CrowdControlKind, turns)
         +ApplyEndOfTurnEffects()
     }
 
     class BattleResult {
         +Creature Winner
         +Creature Loser
     }
 
     class TurnResult {
         +int Creature1Hp
         +int Creature2Hp
         +StatusEffect Creature1Status
         +StatusEffect Creature2Status
         +CrowdControlKind Creature1CrowdControl
         +CrowdControlKind Creature2CrowdControl
         +bool BattleEnded
         +BattleResult? FinalResult
     }
 
     class Move {
         <<abstract record>>
     }
     class TargetedMove {
         <<abstract record>>
         +Creature Source
         +Creature Destination
     }
     class SelfMove {
         <<abstract record>>
         +Creature Self
     }
 
     class DamageMove {
         +int DamageAmount
         +DamageKind Kind
         +int ManaCost
     }
     class StatusDamageMove {
         +int DamageAmount
         +DamageKind Kind
         +StatusEffect Effect
         +int ManaCost
     }
     class CrowdControlMove {
         +int Turns
         +CrowdControlKind CrowdControlType
         +int ManaCost
     }
     class LifestealMove {
         +int DamageAmount
         +DamageKind Kind
         +double HealRatio
         +int ManaCost
     }
     class StatusEffectMove {
         +StatusEffect Effect
         +int ManaCost
     }
     class ManaDrainMove {
         +int ManaAmount
     }
     class ResistanceShredMove {
         +int FlatShred
         +DamageKind Kind
     }
     class HealMove {
         +int HealAmount
         +int ManaCost
     }
     class ShieldMove {
         +int ShieldAmount
         +int ManaCost
     }
     class ManaBurnMove {
         +int ManaAmount
     }
     class ManaRestoreMove {
         +int ManaAmount
     }
     class SelfStatusMove {
         +StatusEffect Effect
         +int ManaCost
     }
 
     class AbilityDefinition {
         +string Id
         +string Name
         +AbilityTarget Target
         +AbilityTag Tags
         +int ManaCost
         +CreateMove(source, target) Move
     }
 
     class AbilityCatalog {
         <<static>>
         +IReadOnlyCollection~AbilityDefinition~ All
         +TryGetById(id) bool
     }
 
     class StatusEffect {
         <<enumeration>>
         None
         Poison
         Burn
         Paralysis
         Sleep
         Freeze
         Toxic
         Bleed
         Haste
         Slow
     }
 
     class CrowdControlKind {
         <<enumeration>>
         None
         Silence
         Stun
     }
 
     class DamageKind {
         <<enumeration>>
         Physical
         Magical
     }
 
     class AbilityTarget {
         <<enumeration>>
         Self
         Enemy
     }
 
     class AbilityTag {
         <<enumeration>>
         Damage
         Heal
         Shield
         Status
         CrowdControl
         Lifesteal
     }
 
     %% ─── APPLICATION LAYER ──────────────────────────────────────
     class BattleSession {
         +string BattleId
         +Battle Battle
         +int RoundNumber
         +int StateVersion
         +int EnemyAttackPower
         +MatchStatus MatchStatus
         +string? HostPlayerId
         +string? GuestPlayerId
         +string? CurrentTurnCreatureId
         +string? ForcedWinnerCreatureId
         +BattleEndReason ForcedEndReason
         +bool IsConcluded
         +InitializeLobby(hostPlayerId)
         +JoinGuest(guestPlayerId)
         +AdvanceRound()
         +Concede(creatureId)
         +EndByDisconnect(creatureId)
         +EnsureCurrentTurnCreature(creatureId)
         +EnsurePlayerOwnsCreature(playerId, creatureId)
         +GetAssignedCreatureIdForPlayer(playerId) string
         +IsMultiplayerMatch() bool
     }
 
     class MatchStatus {
         <<enumeration>>
         WaitingForOpponent
         Ready
         InProgress
         Completed
     }
 
     class BattleEndReason {
         <<enumeration>>
         None
         Eliminated
         Forfeit
         Disconnect
     }
 
     %% ─── PERSISTENCE LAYER ──────────────────────────────────────
     class BattleSessionEntity {
         +string BattleId
         +string? HostPlayerId
         +string? GuestPlayerId
         +int MatchStatus
         +int RoundNumber
         +int StateVersion
         +int EnemyAttackPower
         +string? CurrentTurnCreatureId
         +string? ForcedWinnerCreatureId
         +int ForcedEndReason
         +DateTime CreatedAt
         +DateTime UpdatedAt
     }
 
     class CreatureSnapshotEntity {
         +int Id
         +string BattleId
         +string CreatureId
         +string Name
         +int Hp
         +int MaxHp
         +int Mana
         +int MaxMana
         +int Shield
         +string StatusEffectsJson
         +DateTime CreatedAt
         +DateTime UpdatedAt
     }
 
     %% ─── RELATIONSHIPS ──────────────────────────────────────────
     Battle "1" *-- "2" Creature : contains
     Battle ..> TurnResult : produces
     Battle ..> BattleResult : produces
 
     Move <|-- TargetedMove
     Move <|-- SelfMove
     TargetedMove <|-- DamageMove
     TargetedMove <|-- StatusDamageMove
     TargetedMove <|-- CrowdControlMove
     TargetedMove <|-- LifestealMove
     TargetedMove <|-- StatusEffectMove
     TargetedMove <|-- ManaDrainMove
     TargetedMove <|-- ResistanceShredMove
     SelfMove <|-- HealMove
     SelfMove <|-- ShieldMove
     SelfMove <|-- ManaBurnMove
     SelfMove <|-- ManaRestoreMove
     SelfMove <|-- SelfStatusMove
 
     AbilityCatalog "1" o-- "many" AbilityDefinition : catalogs
     AbilityDefinition ..> Move : creates
 
     Creature --> StatusEffect : has
     Creature --> CrowdControlKind : has
 
     BattleSession "1" *-- "1" Battle : owns
     BattleSession --> MatchStatus : state
     BattleSession --> BattleEndReason : endReason
 
     BattleSessionEntity "1" *-- "2" CreatureSnapshotEntity : snapshots
