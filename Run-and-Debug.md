# Run and Debug

## Local Run via .NET CLI

### Backend API
```bash
dotnet run --project MysticRiver.HttpApi/MysticRiver.HttpApi.csproj
```

### WPF Client
```bash
dotnet run --project MysticRiver.Client/MysticRiver.Client.csproj
```

## Build Check
```bash
dotnet build MysticRiver.slnx
```

## Debugging Tips
- Start backend before client.
- Verify API base URL configuration first if client cannot connect.
- Capture backend logs for action validation and combat resolution issues.
- Reproduce deterministic scenarios with fixed inputs when debugging combat outcomes.

## Common Issues
- Port conflicts from previously running API instances
- Mismatched development configuration values
- Client endpoint pointing to a stale or wrong backend address
