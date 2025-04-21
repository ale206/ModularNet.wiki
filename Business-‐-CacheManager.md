# Overview

The `CacheManager` class, part of the `ModularNet.Business.Implementations` namespace, provides a unified interface (`ICacheManager`) for interacting with different types of caches within the application, namely In-Memory cache and Redis cache. It acts as a facade, allowing other services to perform cache operations (save, get, remove) without needing direct knowledge of the specific underlying cache implementation being targeted.

A key feature of this manager is its ability to enable or disable specific cache types based on application settings.

# Dependencies

The `CacheManager` relies on the following components injected via its constructor:

* `ILogger<CacheManager>`: For logging cache operations and potential issues.
* `IRedisRepository`: An interface (implemented in Infrastructure) for interacting directly with the Redis cache.
* `IInMemoryCacheRepository`: An interface (implemented in Infrastructure or potentially Business) for interacting with the local in-memory cache.
* `IConfiguration`: Used to access application settings, specifically to retrieve the `AppSettings` object during construction.

The manager reads and stores the `AppSettings` in its constructor to check the `MemoryCacheEnabled` and `RedisCacheEnabled` flags later.

# Core Logic & Methods

The manager routes cache operations based on the specified `CacheType` enum and checks if that cache type is enabled in the application settings (`AppSettings.ModularNetConfig`).

* **`async Task SaveInCache<T>(string item, T value, CacheType cacheType, int cacheExpirationSeconds = 30)`**
    * **Purpose:** Saves a generic value (`value`) associated with a specific key (`item`) into the cache specified by `cacheType`.
    * **Mechanism:**
        1. Uses a `switch` statement on the `cacheType` parameter (`CacheType.InMemory` or `CacheType.Redis`).
        2. **Checks if Enabled:** Before delegating, it checks the corresponding boolean flag (`_appSettings.ModularNetConfig.MemoryCacheEnabled` or `_appSettings.ModularNetConfig.RedisCacheEnabled`).
        3. **Delegates Operation:** If the specified cache type is enabled, it calls the appropriate repository method (`_inMemoryCacheRepository.SaveToInMemoryCache` or `_redisRepository.SaveToRedisCache`), passing the key, value, and expiration time (defaulting to 30 seconds if not provided).
        4. If the cache type is disabled or unknown, the operation is skipped or an `ArgumentOutOfRangeException` is thrown, respectively.

* **`async Task<T?> GetFromCache<T>(string itemKey, CacheType cacheType)`**
    * **Purpose:** Retrieves a cached item of type `T` using its `itemKey` from the cache specified by `cacheType`.
    * **Mechanism:**
        1. Uses a `switch` statement on `cacheType`.
        2. **Checks if Enabled:** Verifies if the target cache type is enabled in settings.
        3. **Delegates Operation:** If enabled, it calls the appropriate repository method (`_inMemoryCacheRepository.GetFromInMemoryCache` or `_redisRepository.GetFromRedisCache`) to retrieve the data.
        4. **Handles Disabled Cache:** If the specified cache type is disabled in settings, it returns the default value for type `T` (e.g., `null` for objects).
        5. Throws `ArgumentOutOfRangeException` for unknown cache types.

* **`async Task RemoveFromCache(string item, CacheType cacheType)`**
    * **Purpose:** Removes a cached item identified by `item` (key) from the cache specified by `cacheType`.
    * **Mechanism:**
        1. Uses a `switch` statement on `cacheType`.
        2. **Checks if Enabled:** Checks if the target cache type is enabled.
        3. **Delegates Operation:** If enabled, it calls the appropriate repository method (`_inMemoryCacheRepository.RemoveFromInMemoryCache` or `_redisRepository.RemoveFromRedisCache`) to remove the item.
        4. If the cache type is disabled or unknown, the operation is skipped or an `ArgumentOutOfRangeException` is thrown.

## Role in ModularNet Architecture

Positioned in the **Business Logic layer**, the `CacheManager` serves as an abstraction layer over caching infrastructure.

* **Facade Pattern:** It simplifies interaction with different cache types through a single interface (`ICacheManager`).
* **Configuration-Driven Behavior:** Allows enabling/disabling caching strategies via `appsettings.json` without code changes in the components using `ICacheManager`.
* **Decoupling:** It decouples business logic components that need caching from the specific implementation details of `IInMemoryCacheRepository` and `IRedisRepository` (which reside in the Infrastructure layer).