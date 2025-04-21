# Overview

The `InMemoryCacheRepository`, located in the `ModularNet.Infrastructure.Implementations` namespace, provides a simple, in-process memory caching implementation. It implements the `IInMemoryCacheRepository` interface.

This repository stores cached data directly in a `List<InMemoryCacheItem>` within the application's memory space. It includes basic functionality for adding, retrieving, removing, and expiring cached items based on time.

# Dependencies

* `ILogger<InMemoryCacheRepository>`: Used for logging cache operations.

# Internal State

* `_memoryCacheItems`: A `List<InMemoryCacheItem>` holding the actual cache data. Each `InMemoryCacheItem` likely stores the key, value, and expiration timestamp.
* `_syncLock`: An `object` used with `lock` statements to provide basic thread safety when multiple requests might try to access or modify the `_memoryCacheItems` list concurrently.

# Core Logic & Methods

All public methods that interact with the `_memoryCacheItems` list utilize a `lock (_syncLock)` statement to prevent race conditions in multi-threaded environments.

* **`async Task SaveToInMemoryCache<T>(string item, T value, int cacheExpirationSeconds)`**:
    * **Purpose:** Adds or updates an item in the cache.
    * **Mechanism:**
        1. Acquires the lock.
        2. **Cleans Expired:** First calls the internal `RemoveExpiredItemsFromInMemoryCache()` method to remove any stale items.
        3. Checks if the `value` to be cached is `null`. If so, it exits (doesn't explicitly cache nulls this way).
        4. Checks if an item with the same `item` key already exists by calling `GetFromInMemoryCache`.
        5. If it exists, removes the old item(s) using `_memoryCacheItems.RemoveAll`.
        6. Creates a new `InMemoryCacheItem` storing the `item` (key), `value`, and calculates the `ExpirationDate` (current UTC time + `cacheExpirationSeconds`).
        7. Adds the new item to the `_memoryCacheItems` list.
        8. Releases the lock.

* **`async Task<T?> GetFromInMemoryCache<T>(string item)`**:
    * **Purpose:** Retrieves an item from the cache by its key.
    * **Mechanism:**
        1. Acquires the lock.
        2. **Cleans Expired:** Calls `RemoveExpiredItemsFromInMemoryCache()` first.
        3. Uses LINQ `FirstOrDefault` to search the `_memoryCacheItems` list for an entry matching the `item` key.
        4. If no item is found, or the found item's value is null, returns `default(T)` (e.g., `null` for reference types).
        5. If an item is found, casts its stored `ItemValue` (which is likely stored as `object`) to the requested type `T?` and returns it.
        6. Releases the lock.

* **`async Task RemoveFromInMemoryCache(string item)`**:
    * **Purpose:** Removes one or more items from the cache based on the specified key.
    * **Mechanism:**
        1. Acquires the lock.
        2. Uses `_memoryCacheItems.RemoveAll` to remove all entries where the `ItemKey` matches the provided `item`.
        3. Releases the lock.

* **`async Task RemoveExpiredItemsFromInMemoryCache()`**: (Public, but used internally by Save/Get)
    * **Purpose:** Cleans the cache by removing all items whose expiration date is in the past.
    * **Mechanism:**
        1. Acquires the lock.
        2. Uses `_memoryCacheItems.RemoveAll` with a lambda expression (`item => item.ExpirationDate <= DateTime.UtcNow`) to filter and remove expired items.
        3. Releases the lock.
    * **Expiration Strategy:** Note that expiration is handled *lazily*. Items are only removed when a `Save`, `Get`, or explicit `RemoveExpiredItems` operation occurs, not by a background timer.

# Limitations

This implementation provides basic caching but has limitations:

* **Not Distributed:** The cache exists only in the memory of a single application process. It is **not suitable** if the application is deployed across multiple instances (e.g., in a load-balanced environment or web farm), as each instance would have its own independent and inconsistent cache. Use Redis or another distributed cache for such scenarios.
* **Potential Memory Growth:** There's no built-in limit on the number of items or total size. The `List` could potentially grow very large, consuming significant application memory.
* **Basic Thread Safety:** Uses `lock`, which is functional but can become a contention point under extremely high concurrent load compared to more specialized concurrent collections.

# Role in ModularNet Architecture

Positioned in the **Infrastructure layer**, this class provides a concrete implementation of the `IInMemoryCacheRepository` interface. It serves as one of the caching strategies selectable via the `CacheManager` when `CacheType.InMemory` is specified and enabled in the application settings.

## DI Registration

Crucially, due to its in-memory state (`_memoryCacheItems`), the `InMemoryCacheRepository` **must** be registered as a **Singleton** in the Dependency Injection container in `Program.cs`. This ensures that all services within the same application process instance share the exact same cache data throughout the application's lifetime. Registering it as Scoped or Transient would result in data loss between requests.