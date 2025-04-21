# Overview

The `RedisRepository`, located in the `ModularNet.Infrastructure.Implementations` namespace, provides the concrete implementation for interacting with a Redis distributed cache. It implements the `IRedisRepository` interface and handles operations like saving, retrieving, and deleting data in Redis, including necessary serialisation for complex objects.

# Dependencies

This repository depends on the following injected services:

* `IRedisConnectionFactory`: Used to obtain the connection string and an `IDatabase` instance (from `StackExchange.Redis`) for interacting with the Redis server.
* `ILogger<RedisRepository>`: For logging repository operations.
* `IHostingEnvironment` (or `IWebHostEnvironment`): Used to determine the current runtime environment, primarily for applying a key prefix in development.

# Key Prefixing

* **`GetRedisKey(string itemKey)` (Private Method)**: This helper method modifies the cache key based on the environment:
    * If the application is running in the `Development` environment (`_hostingEnvironment.IsDevelopment()` is true), it prepends the prefix `_local_` to the `itemKey`.
    * Otherwise (in Staging, Production, etc.), it uses the `itemKey` as is.
    * It returns the potentially prefixed key as a `StackExchange.Redis.RedisKey`.
    * **Purpose:** This prefixing prevents key collisions between different developers using a shared development Redis instance or between development and deployed environments.

# Responsibilities & Methods

### `async Task SaveToRedisCache<T>(string itemKey, T value, int cacheExpirationSeconds)`

* **Purpose:** Saves or updates a value in Redis associated with a specific key, applying an expiration time. Handles serialization for non-primitive types.
* **Mechanism:**
    1. Checks if the input `value` is `null` and returns early if it is.
    2. Retrieves the Redis connection string and `IDatabase` instance via `_redisConnectionFactory`.
    3. Gets the environment-specific key using `GetRedisKey(itemKey)`.
    4. **Serialization:** Determines if the type `T` is a primitive type (like `int`, `bool`) or `string`.
        * If primitive/string, the value is converted directly to `RedisValue`.
        * If it's a complex object, it's serialized into a JSON string using **Newtonsoft.Json** (`JsonConvert.SerializeObject`) before being converted to `RedisValue`.
    5. Calls `redisDb.StringSetAsync` to store the key, the prepared `RedisValue`, and the expiration time (converted from `cacheExpirationSeconds` to a `TimeSpan`).

### `async Task<T?> GetFromRedisCache<T>(string itemKey)`

* **Purpose:** Retrieves a value from Redis by its key and deserializes it back to the requested type `T` if necessary.
* **Mechanism:**
    1. Retrieves the Redis connection string and `IDatabase` instance.
    2. Gets the environment-specific key using `GetRedisKey(itemKey)`.
    3. Calls `redisDb.StringGetAsync` to fetch the value associated with the key as a `RedisValue`.
    4. If the returned value is null or empty (`stringFromRedis.IsNullOrEmpty`), returns `default(T)`.
    5. **Deserialization:** Checks if the target type `T` is primitive or string.
        * If primitive/string, converts the Redis value (string) to type `T` using `Convert.ChangeType`.
        * If it's a complex type, assumes the stored value is JSON and deserializes it back into an object of type `T` using **Newtonsoft.Json** (`JsonConvert.DeserializeObject<T>`).
    6. Returns the retrieved and potentially deserialized value.

### `async Task RemoveFromRedisCache(string itemKey)`

* **Purpose:** Deletes a key and its associated value from the Redis cache.
* **Mechanism:**
    1. Retrieves the Redis connection string and `IDatabase` instance.
    2. Gets the environment-specific key using `GetRedisKey(itemKey)`.
    3. Calls `redisDb.KeyDeleteAsync` with the key to remove the item from Redis.

# Technology

* **Redis Client:** Uses the **`StackExchange.Redis`** library for all Redis interactions (`IDatabase`, `RedisKey`, `RedisValue`, etc.).
* **Serialization:** Uses **Newtonsoft.Json** (`JsonConvert`) for serialising and deserialising complex objects stored as JSON strings in Redis.

# Role in ModularNet Architecture

As a component of the **Infrastructure layer**, the `RedisRepository`:

* Implements the `IRedisRepository` contract, providing the concrete logic for Redis cache operations.
* Encapsulates the specifics of using the `StackExchange.Redis` client library, including serialisation and environment-specific key handling.
* Is used by the `CacheManager` in the Business Logic layer when `CacheType.Redis` is chosen and enabled.
* Relies on `IRedisConnectionFactory` for obtaining the necessary `IDatabase` instance.