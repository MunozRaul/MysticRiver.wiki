# Getting Started

## Purpose
This page helps contributors run Mystic River locally with minimal setup friction.

## Prerequisites
- .NET SDK (version required by the solution)
- Git
- Optional: Docker Desktop for container workflows
- Optional: Kubernetes tooling for manifest validation

## Clone and Open
```bash
git clone https://github.com/MunozRaul/MysticRiver.git
cd MysticRiver
```

Open `MysticRiver.slnx` in your IDE.

## Solution Structure
- `MysticRiver.HttpApi`: backend API and orchestration
- `MysticRiver.Client`: WPF desktop client
- `MysticRiver.Contracts`: shared contracts/DTOs
- `k8s/`: deployment manifests for base and environments

## First Local Run
1. Start the backend API.
2. Start the WPF client.
3. Confirm the client can reach the API endpoint.

See [Run and Debug](Run-and-Debug) for concrete commands and profiles.
