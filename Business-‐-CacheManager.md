# Overview

This `CacheManager` class, located in the `ModularNet.Business.Implementations` namespace, serves as the primary service within the Business Logic layer for interacting with the application's caching mechanisms. It implements the `ICacheManager` interface.

Compared to a previous version, this implementation acts as a **thin facade**, directly delegating caching operations (Save, Get, Remove) to an injected `ICacheRepository`. The responsibility for handling different cache types (`CacheType.InMemory`, `CacheType.Redis`) and checking configuration flags (like whether a cache type is enabled) now resides within the implementation of `ICacheRepository`.

## Dependencies

This manager relies on the following injected services:

* `ILogger<CacheManager>`: For logging cache operations initiated through the manager.
* `ICacheRepository`: An interface (likely implemented in the Infrastructure layer) that abstracts the underlying cache storage mechanisms. This repository is responsible for handling the actual interaction with In-Memory or Redis caches based on the provided `CacheType`.

## Responsibilities & Methods

The manager simply passes requests along to the injected repository:

### `async Task SaveInCache<T>(string item, T value, CacheType cacheType, int cacheExpirationSeconds = 30)`

* **Purpose:** Requests the saving of an item to the specified cache type via the repository.
* **Mechanism:** Directly calls `_cacheRepository.SaveInCache`, passing along the `item` key, `value`, `cacheType`, and `cacheExpirationSeconds`. The repository implementation handles the logic, including potentially checking if the specified `cacheType` is enabled in settings.

### `async Task<T?> GetFromCache<T>(string itemKey, CacheType cacheType)`

* **Purpose:** Requests the retrieval of an item from the specified cache type via the repository.
* **Mechanism:** Directly calls `_cacheRepository.GetFromCache<T>`, passing the `itemKey` and `cacheType`. The repository implementation handles retrieving from the correct store and potentially returning `default(T)` if the cache type is disabled or the item is not found.

### `async Task RemoveFromCache(string item, CacheType cacheType)`

* **Purpose:** Requests the removal of an item from the specified cache type via the repository.
* **Mechanism:** Directly calls `_cacheRepository.RemoveFromCache`, passing the `item` key and `cacheType`.

### `async Task RemoveExpiredItems(CacheType cacheType)` (Private Method)

* **Purpose:** Initiates the removal of expired items for a specific cache type.
* **Mechanism:** Directly calls `_cacheRepository.RemoveExpiredItems`, passing the `cacheType`. *(Note: This method is private in the manager but shows that cleanup logic is also delegated).*

## Role in ModularNet Architecture

Positioned in the **Business Logic layer**, this revised `CacheManager`:

* Acts as a clean, thin facade over the `ICacheRepository`.
* Provides a stable `ICacheManager` interface for other business components to depend on for caching needs.
* Decouples business logic from the complexities of cache selection and implementation details, which are now fully encapsulated within the `ICacheRepository` implementation(s) in the Infrastructure layer. This improves Separation of Concerns compared to implementations where the manager contains switching logic