# `SecretsManager` (`ModularNet.Business.Implementations`)

Implements `ISecretsManager` to retrieve and cache secrets from Azure Key Vault. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `ISecretsRepository`, `ILogger<SecretsManager>`, `ICacheManager`

## Methods

- **`Task<string?> GetSecretAndCacheIt(string secretName)`**: Checks `CacheType.InMemory` for `secretName`. On cache miss, retrieves the secret via `_secretsRepository.GetSecret(secretName)`, caches it in memory for 1 week (`604800` seconds), and returns the value.
- **`Task SetSecret(string secretName, string secretValue)`**: Contract defined in `ISecretsManager` for persisting secrets (commented out in current manager implementation).
