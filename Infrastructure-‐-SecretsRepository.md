# `SecretsRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `ISecretsRepository` to fetch secrets from **Azure Key Vault** using `SecretClient` and `DefaultAzureCredential`. Registered as a **Singleton** in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IConfiguration`, `ILogger<SecretsRepository>`

## Methods

- **`Task<string?> GetSecret(string secretName)`**: Connects to `AppSettings:KeyVault:VaultUri` using `DefaultAzureCredential`, calls `secretClient.GetSecretAsync(secretName)`, and returns `secret.Value.Value`.
