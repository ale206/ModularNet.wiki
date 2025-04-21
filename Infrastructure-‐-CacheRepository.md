# Overview

The `CacheRepository` class, implemented within the `ModularNet.Infrastructure.Implementations` namespace, serves as the central dispatcher for caching operations within the infrastructure layer. It implements the `ICacheRepository` interface.

Its primary responsibility is to route cache requests (Save, Get, Remove) to the appropriate underlying cache repository implementation (`IInMemoryCacheRepository` or `IRedisRepository`) based on the specified `CacheType` enum parameter. It also checks application settings to ensure the target cache type is enabled before performing the operation.

This class effectively encapsulates the logic for selecting and interacting with different configured caching mechanisms.

# Dependencies

This repository coordinates access to different cache types and relies on:

* `ILogger<CacheRepository>`: For logging repository operations.
* `IRedisRepository`: The concrete repository implementation for interacting with Redis.
* `IInMemoryCacheRepository`: The concrete repository implementation for interacting with the in-memory cache.
* `IConfiguration`: Used to access application settings (`AppSettings`) to check if specific cache types are enabled. The `AppSettings` object is retrieved and stored during construction.

# Responsibilities & Methods

The repository uses the `CacheType` parameter in each method to determine the target cache and checks the corresponding enable flag (`MemoryCacheEnabled` or `RedisCacheEnabled`) from `AppSettings.ModularNetConfig`.

### `async Task SaveInCache<T>(string item, T value, CacheType cacheType, int cacheExpirationSeconds = 30)`

* **Purpose:** Saves an item to the specified cache (In-Memory or Redis), but only if that cache type is enabled in the configuration.
* **Mechanism:**
    1. Uses a `switch` statement based on the `cacheType`.
    2. **If `CacheType.InMemory`:** Checks `_appSettings.ModularNetConfig.MemoryCacheEnabled`. If `true`, it delegates the call to `_inMemoryCacheRepository.SaveToInMemoryCache`.
    3. **If `CacheType.Redis`:** Checks `_appSettings.ModularNetConfig.RedisCacheEnabled`. If `true`, it delegates the call to `_redisRepository.SaveToRedisCache`.
    4. Throws `ArgumentOutOfRangeException` if an unknown `cacheType` is provided.

### `async Task<T?> GetFromCache<T>(string itemKey, CacheType cacheType)`

* **Purpose:** Retrieves an item from the specified cache, returning `default(T)` if the cache type is disabled or the item is not found in the enabled cache.
* **Mechanism:**
    1. Uses a `switch` based on `cacheType`.
    2. **If `CacheType.InMemory`:** Checks `MemoryCacheEnabled`. If `true`, delegates to `_inMemoryCacheRepository.GetFromInMemoryCache` and returns the result. If `false`, returns `default(T)`.
    3. **If `CacheType.Redis`:** Checks `RedisCacheEnabled`. If `true`, delegates to `_redisRepository.GetFromRedisCache` and returns the result. If `false`, returns `default(T)`.
    4. Throws `ArgumentOutOfRangeException` for unknown types.

### `async Task RemoveFromCache(string item, CacheType cacheType)`

* **Purpose:** Removes an item from the specified cache, if that cache type is enabled.
* **Mechanism:**
    1. Uses a `switch` based on `cacheType`.
    2. **If `CacheType.InMemory`:** Checks `MemoryCacheEnabled`. If `true`, delegates to `_inMemoryCacheRepository.RemoveFromInMemoryCache`.
    3. **If `CacheType.Redis`:** Checks `RedisCacheEnabled`. If `true`, delegates to `_redisRepository.RemoveFromRedisCache`.
    4. Throws `ArgumentOutOfRangeException` for unknown types.

### `async Task RemoveExpiredItems(CacheType cacheType)`

* **Purpose:** Triggers the removal of expired items for the specified cache type, if enabled.
* **Mechanism:**
    1. Uses a `switch` based on `cacheType`.
    2. **If `CacheType.InMemory`:** Checks `MemoryCacheEnabled`. If `true`, delegates to `_inMemoryCacheRepository.RemoveExpiredItemsFromInMemoryCache`.
    3. **If `CacheType.Redis`:** Currently performs no action (`break;`). This implies Redis manages its own expirations, or cleanup is handled externally.
    4. Throws `ArgumentOutOfRangeException` for unknown types.

# Role in ModularNet Architecture

Positioned in the **Infrastructure layer**, the `CacheRepository`:

* Implements the `ICacheRepository` interface, acting as the **dispatcher** or **strategy selector** based on the `CacheType`.
* Encapsulates the logic for checking configuration flags (`MemoryCacheEnabled`, `RedisCacheEnabled`) before interacting with specific cache implementations.
* Depends on the concrete implementations for each cache type (`IInMemoryCacheRepository`, `IRedisRepository`).
* Is consumed by the `CacheManager` (Business Logic layer), abstracting away the details of cache selection and configuration checks from the manager.