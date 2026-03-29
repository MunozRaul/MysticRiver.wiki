# Development Setup

## Objectives
- Keep local environments reproducible.
- Reduce onboarding time.
- Avoid environment-specific bugs.

## Recommended Tools
- IDE with .NET and WPF support
- `dotnet` CLI
- Docker Desktop
- A REST client for API endpoint checks

## Configuration Files
- `MysticRiver.HttpApi/appsettings.json`
- `MysticRiver.HttpApi/appsettings.Development.json`
- `MysticRiver.HttpApi/Properties/launchSettings.json`

## Developer Workflow
1. Pull latest changes from `main`.
2. Build solution.
3. Run backend and client.
4. Execute tests.
5. Commit small, focused changes.

## Branching and PR Guidance
- Use short-lived feature branches.
- Keep PRs focused on one concern.
- Link architecture-impacting changes to an ADR.

## Local k8s setup
[here](https://github.com/MunozRaul/MysticRiver/blob/main/docs/local_k8s_setup.md)
