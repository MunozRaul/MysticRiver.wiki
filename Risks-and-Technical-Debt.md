# Risks and Technical Debt

## Current Risks
1. State synchronization drift under reconnect or unstable network conditions
2. Edge-case complexity in deterministic round resolution
3. Late communication model decisions affecting both client and API implementation
4. Insufficient automated test coverage for high-impact gameplay scenarios
5. Student team availability changes during exam phases and parallel course deadlines
6. Underestimation of integration effort across client, API, and domain layers

## Existing Technical Debt Candidates
- Placeholder or evolving contracts that may require versioning strategy
- Limited telemetry/log structure for fast root-cause analysis during demos
- Incomplete failure-mode handling for reconnect and session recovery
- Temporary workarounds introduced to meet milestone deadlines

## Mitigation Approach
- Track each risk with owner, impact, probability, and next action.
- Review risks weekly and before every milestone demo.
- Reserve explicit buffer time for integration and bug fixing.
- Link mitigation work to tests, ADR updates, and sprint goals.
- Keep scope realistic: prioritize a stable deterministic core over feature breadth.
