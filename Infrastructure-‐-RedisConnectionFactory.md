# Overview

The `RedisConnectionFactory`, located in the `ModularNet.Infrastructure.Implementations` namespace, is responsible for managing the connection to the Redis cache server. It implements the `IRedisConnectionFactory` interface.

Its key roles include retrieving the correct Redis connection string based on the environment, establishing a shared connection using the `StackExchange.Redis` library, and providing access to the Redis database interface (`IDatabase`) for cache operations. It utilizes a lazy initialization pattern to ensure the connection is created efficiently only when first needed.

# Dependencies

This factory relies on the following injected services:

* `IConfiguration`: Accesses base configuration, primarily for the development Redis connection string.
* `IHostingEnvironment` (or `IWebHostEnvironment`): Determines the current runtime environment.
* `ISecretsRepository`: Retrieves secrets, specifically the Redis connection string in non-development environments.
* `ILogger<RedisConnectionFactory>`: For logging factory operations. *(Note: The constructor log message currently references `nameof(DbConnectionFactory)` incorrectly; it should likely be `nameof(RedisConnectionFactory)`).*

# Internal State & Initialization

* **`_lazyConnection`**: A `Lazy<Task<ConnectionMultiplexer>>`. This field holds a lazily-initialized task that resolves to a single, shared `ConnectionMultiplexer` instance. The `ConnectionMultiplexer` is the core object provided by the `StackExchange.Redis` library for interacting with Redis and is designed to be shared throughout the application's lifetime.
* **Constructor Logic**: The constructor initializes `_lazyConnection`, providing the private `InitializeConnectionAsync` method as the factory function. This means the actual connection attempt only happens the first time `_lazyConnection.Value` is accessed.
* **`InitializeConnectionAsync()` (Private Method)**: This asynchronous method is responsible for:
    1. Calling `GetRedisConnectionString()` to obtain the environment-appropriate connection string.
    2. Calling `StackExchange.Redis.ConnectionMultiplexer.ConnectAsync()` with the connection string to establish the actual connection to the Redis server(s).
    3. Returning the connected `ConnectionMultiplexer` instance.

# Responsibilities & Methods

### `async Task<string> GetRedisConnectionString()`

* **Purpose:** Determines and returns the correct Redis connection string based on the current environment.
* **Mechanism:**
    1. Checks if the environment is `Development`.
    2. **If Development:** Retrieves the connection string named `"RedisConnectionString"` from `IConfiguration`. Throws an exception if not found.
    3. **If Not Development:** Fetches the connection string from the secure secret store using `_secretsRepository.GetSecret("redis-connection-string")`. Throws an exception if the secret is not found.
    4. *(Note: Contains a `//TODO` comment regarding potential future logic for differentiating non-development environments).*

### `async Task<IDatabase> GetRedisDatabase(string connectionString)`

* **Purpose:** Provides an `IDatabase` instance from the shared `ConnectionMultiplexer`, allowing interaction with the Redis cache.
* **Mechanism:**
    1. **Ignores Input Parameter:** Note that the `connectionString` parameter passed to this method is **ignored** in the current implementation. The connection is solely managed internally via `_lazyConnection`.
    2. **Get Connection:** Awaits `_lazyConnection.Value` to get the singleton `ConnectionMultiplexer` instance (triggering initialization on the first call).
    3. **Get Database:** Calls the `GetDatabase()` method on the `ConnectionMultiplexer` instance to obtain an `IDatabase` object.
    4. Returns the `IDatabase` instance.

# Technology

* **Redis Client:** Uses the **`StackExchange.Redis`** library, the recommended high-performance client for .NET.
* **Connection Management:** Leverages `ConnectionMultiplexer` for efficient connection handling and `Lazy<T>` for thread-safe, lazy initialization of the singleton connection instance.

# Role in ModularNet Architecture

As part of the **Infrastructure layer**, the `RedisConnectionFactory`:

* **Centralizes Redis Connection:** Manages the lifecycle and access to the core `ConnectionMultiplexer`.
* **Environment-Aware Configuration:** Encapsulates the logic for securely retrieving the Redis connection string based on the environment.
* **Abstraction:** Provides the `IRedisConnectionFactory` interface, allowing the `RedisRepository` to obtain an `IDatabase` instance without needing direct access to configuration, secrets, or the complexities of managing the `ConnectionMultiplexer`.

## DI Registration

Crucially, the `RedisConnectionFactory` and its interface `IRedisConnectionFactory` **must** be registered as a **Singleton** in the Dependency Injection container in `Program.cs`. This is essential because the underlying `ConnectionMultiplexer` object is designed by `StackExchange.Redis` to be a long-lived, shared object reused throughout the application's lifetime for optimal performance and resource management. The `Lazy<T>` pattern used here facilitates this singleton lifecycle.