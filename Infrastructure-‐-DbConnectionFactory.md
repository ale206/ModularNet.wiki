# `DbConnectionFactory` (`ModularNet.Infrastructure.Implementations`)

Implements `IDbConnectionFactory` to resolve the MySQL connection string by environment, create `MySqlConnection` instances configured for Dapper, and manage the scoped connection and transaction lifecycle. Registered as `Scoped` in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `IHostingEnvironment`, `ISecretsRepository`, `ILogger<DbConnectionFactory>`

## Properties & Methods

- **`DbTransaction? CurrentDbTransaction { get; }`**: The active transaction on the scoped connection, or `null` if running in autocommit mode.
- **`Task<DbConnection> GetConnection()`**: Lazily creates, opens, and caches the scoped `DbConnection` for reuse across all repositories in the request.
- **`Task<string> GetDbConnectionString()`**: Returns `ConnectionStrings:ModularNetConnectionString` from `IConfiguration` in `Development`, or fetches the `"connection-string"` secret via `_secretsRepository.GetSecret` in non-Development environments.
- **`DbConnection GetDbConnection(string connectionString)`**: Sets `Dapper.DefaultTypeMap.MatchNamesWithUnderscores = true` and returns a new `MySqlConnection(connectionString)`.
- **`Task BeginTransaction()`**: Begins a database transaction on the scoped connection.
- **`Task CommitTransaction()`**: Commits and disposes the active transaction.
- **`Task RollbackTransaction()`**: Rolls back and disposes the active transaction.
