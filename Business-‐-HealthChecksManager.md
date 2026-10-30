# `HealthChecksManager` (`ModularNet.Business.Implementations`)

Implements `IHealthChecksManager` for database connectivity and host checks. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IHealthChecksRepository`, `ILogger<HealthChecksManager>`

## Methods

- **`Task CheckDbConnection()`**: Delegates database connectivity verification to `_healthChecksRepository.CheckDbConnection()`.
- **`Task<string> GetLocalIp()`**: Resolves and returns the local machine's IPv4 address via `Dns.GetHostEntryAsync`.
