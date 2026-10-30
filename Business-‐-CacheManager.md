# `CacheManager` (`ModularNet.Business.Implementations`)

Implements `ICacheManager` and routes cache operations to either the in-memory cache or Redis based on `CacheType`. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `ILogger<CacheManager>`, `IInMemoryCacheRepository`, `IRedisRepository`

## Methods

- **`Task SaveInCache<T>(string item, T value, CacheType cacheType, int cacheExpirationSeconds = 30)`**: Saves `value` under key `item` in `IInMemoryCacheRepository` (`CacheType.InMemory`) or `IRedisRepository` (`CacheType.Redis`).
- **`Task<T?> GetFromCache<T>(string itemKey, CacheType cacheType)`**: Retrieves the cached item from the selected cache store.
- **`Task RemoveFromCache(string item, CacheType cacheType)`**: Removes `item` from the selected cache store.
- **`Task RemoveExpiredItems(CacheType cacheType)` (private)**: Removes expired entries from the in-memory cache (`CacheType.InMemory`).
