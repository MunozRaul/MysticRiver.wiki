# Testing

## Testing Goals
- Verify deterministic battle outcomes.
- Ensure server-side action validation is robust.
- Detect synchronization regressions early.

## Test Layers
- Unit tests for domain combat logic
- API integration tests for endpoint behavior and contract correctness
- Scenario or simulation tests for round resolution behavior

## Recommended Test Conventions
- Name tests by behavior and expected outcome.
- Keep combat tests data-driven where possible.
- Record seed or scenario input for reproducibility.

## Example Commands
```bash
dotnet test
```

If test projects are split later, document individual commands here.

## Quality Gate Proposal
- No merge to `main` with failing tests.
- Architecture-impacting changes should include at least one new or updated test.
