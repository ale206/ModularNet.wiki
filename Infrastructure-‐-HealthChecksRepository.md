# `HealthChecksRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IHealthChecksRepository` to verify MySQL database connectivity. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<HealthChecksRepository>`

## Methods

- **`Task CheckDbConnection()`**: Opens a database connection via `_dbConnectionFactory` and executes `SELECT id FROM user LIMIT 1` using Dapper.
