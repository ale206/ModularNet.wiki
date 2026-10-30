# `SecretsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `ISecretsRepository` to fetch secrets from **Azure Key Vault** using `SecretClient` and `DefaultAzureCredential`. Registered as a **Singleton** in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `ILogger<SecretsRepository>`, `IInMemoryCacheRepository`

## Methods

- **`Task<string?> GetSecret(string secretName)`**: Connects to `AppSettings:KeyVault:VaultUri` using `DefaultAzureCredential`, calls `secretClient.GetSecretAsync(secretName)`, and returns `keyValueSecret.Value`.
- **`Task<string?> GetSecretAndCacheIt(string secretName)`**: Checks the in-memory cache for `secretName`; on cache miss, retrieves the secret from Key Vault, caches it in `IInMemoryCacheRepository` for 1 week (604,800 seconds), and returns the secret value.
- **`Task SetSecret(string secretName, string secretValue)`**: Contract defined in `ISecretsRepository` for setting Key Vault secrets (commented out in current repository implementation).
