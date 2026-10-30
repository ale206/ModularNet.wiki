# `DbConnectionFactory` (`ModularNet.Infrastructure.Implementations`)

Implements `IDbConnectionFactory` to resolve the MySQL connection string by environment and create `MySqlConnection` instances configured for Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `IHostingEnvironment`, `ISecretsRepository`, `ILogger<DbConnectionFactory>`

## Methods

- **`Task<string> GetDbConnectionString()`**: Returns `ConnectionStrings:ModularNetConnectionString` from `IConfiguration` in `Development`, or fetches the `"connection-string"` secret via `_secretsRepository.GetSecret` in non-Development environments.
- **`DbConnection GetDbConnection(string connectionString)`**: Sets `Dapper.DefaultTypeMap.MatchNamesWithUnderscores = true` and returns a new `MySqlConnection(connectionString)`.
