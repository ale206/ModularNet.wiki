# Overview

The `SecretsManager` class, residing in the `ModularNet.Business.Implementations` namespace, acts as the central service for retrieving application secrets. It implements the `ISecretsManager` interface.

Its primary responsibility is to provide access to secret values (likely stored in Azure Key Vault or a similar secure store via the `ISecretsRepository`) while incorporating an in-memory caching layer to improve performance and reduce calls to the underlying secret store.

# Dependencies

This manager utilises the following services injected through its constructor:

* `ISecretsRepository`: An interface (implemented in Infrastructure) that handles the direct interaction with the secure secret storage system (e.g., Azure Key Vault) to fetch secret values.
* `ILogger<SecretsManager>`: Used for logging the manager's operations.
* `ICacheManager`: Provides access to caching mechanisms (specifically In-Memory cache in this implementation) to store retrieved secrets temporarily.

# Core Logic & Methods

## `async Task<string?> GetSecretAndCacheIt(string secretName)`

* **Purpose:** Retrieves the value of a secret identified by `secretName`. It implements a cache-aside pattern: check the cache first, and only query the repository (secret store) if the secret isn't found in the cache.
* **Mechanism:**
    1.  **Check Cache:** It first attempts to retrieve the secret from the In-Memory cache using `_cacheManager.GetFromCache<string>(secretName, CacheType.InMemory)`.
    2.  **Cache Hit:** If the secret value is found in the cache (`secretFromCache != null`), it returns the cached value directly.
    3.  **Cache Miss:** If the secret value is *not* found in the cache (`secretFromCache == null`):
        * It calls `_secretsRepository.GetSecret(secretName)` to fetch the secret from the underlying persistent store (e.g., Key Vault). If the secret doesn't exist in the store, the repository likely returns `null`, which is then defaulted to `string.Empty`.
        * It then saves the retrieved `secretValue` (or `string.Empty`) into the In-Memory cache using `_cacheManager.SaveInCache`. The cache entry is configured to expire after one week (604800 seconds).
        * Finally, it returns the `secretValue` that was fetched from the repository.
    4.  The method effectively ensures that frequent requests for the same secret within a week will likely be served from the fast in-memory cache after the initial retrieval.

## `SetSecret(string secretName, string secretValue)` (Commented Out)

* The code includes a commented-out method `SetSecret`.
* If uncommented, its purpose would likely be to allow setting or updating a secret value in the underlying secret store via the `_secretsRepository.SetSecret` method.
* As it is currently commented out, this functionality is not active.

# Role in ModularNet Architecture

Located in the **Business Logic layer**, the `SecretsManager`:

* Provides a consistent interface (`ISecretsManager`) for accessing secrets throughout the application (e.g., used by `AppSettingsManager`).
* Encapsulates the caching logic, optimizing secret retrieval.
* Decouples the application components that *need* secrets from the specific implementation details of *how* and *where* those secrets are stored (handled by `ISecretsRepository` in the Infrastructure layer).