# `RedisRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IRedisRepository` to read, write, and delete items in Azure Cache for Redis using `StackExchange.Redis` and `Newtonsoft.Json`. Registered in `InfrastructureServiceRegistration.cs` and consumed by `CacheManager`.

**Dependencies:** `IRedisConnectionFactory`, `ILogger<RedisRepository>`, `IHostingEnvironment`, `IConfiguration`

## Methods

- **`Task SaveToRedisCache<T>(string itemKey, T value, int cacheExpirationSeconds)`**: Prefixes `itemKey` with `_local_` in `Development`, serializes complex types to JSON, and writes to Redis with `StringSetAsync` and TTL `cacheExpirationSeconds`.
- **`Task<T?> GetFromRedisCache<T>(string itemKey)`**: Reads from Redis via `StringGetAsync` (with `_local_` key prefix in `Development`) and converts/deserializes the value to `T?`.
- **`Task RemoveFromRedisCache(string itemKey)`**: Deletes the key from Redis via `KeyDeleteAsync`.
