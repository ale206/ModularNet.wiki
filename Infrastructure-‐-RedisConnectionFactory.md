# `RedisConnectionFactory` (`ModularNet.Infrastructure.Implementations`)

Implements `IRedisConnectionFactory` to lazily initialize and share a `StackExchange.Redis.ConnectionMultiplexer` instance. Registered as a **Singleton** in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `IHostingEnvironment`, `ISecretsRepository`, `ILogger<RedisConnectionFactory>`

## Methods

- **`Task<string> GetRedisConnectionString()`**: Returns `ConnectionStrings:RedisConnectionString` from `IConfiguration` in `Development`, or fetches the `"redis-connection-string"` secret via `_secretsRepository.GetSecret` in non-Development environments.
- **`Task<IDatabase> GetRedisDatabase(string connectionString)`**: Awaits the lazily initialized `ConnectionMultiplexer` (`_lazyConnection.Value`) and returns `GetDatabase()`.
