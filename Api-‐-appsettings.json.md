# `appsettings.json` (`ModularNet.Api`)

`appsettings.json` is the single base configuration file for the application. As required by [Coding Standards](https://github.com/ale206/ModularNet/blob/main/coding-standards.md#3-configuration), **secrets must never be stored in `appsettings.json`**.

## How Configuration Is Loaded

1. **`AppSettingsRepository` (`Infrastructure`):** Binds the `AppSettings` section from `IConfiguration` into an `AppSettings` domain object.
2. **`AppSettingsManager` (`Business`):**
   - In **Development**, returns the `AppSettings` instance directly.
   - In **non-Development environments**, overrides sensitive properties (`EncryptionSalt`, `InitializationVector`, `AzureEmailService.ConnectionString`, `AzureEmailService.SenderEmail`) with values retrieved from Azure Key Vault via `ISecretsManager`.
3. **Database & Redis Connection Strings:** Read from `ConnectionStrings` in Development and from Azure Key Vault via `ISecretsRepository` in non-Development environments (handled by `DbConnectionFactory` and `RedisConnectionFactory`).

## Main Sections

- **`Serilog`**: Console sink, enrichers, and minimum log level defaults.
- **`AppSettings`**:
  - `KeyVault`: `VaultUri` for Azure Key Vault.
  - `AzureLogAnalyticsConfig`: `MinimumLevel`.
  - `ModularNetConfig`: `FrontEndBaseUrl`, `IsEmailServiceEnabled`, `EncryptionSalt`, `InitializationVector`, `MemoryCacheEnabled`, `RedisCacheEnabled`.
  - `AzureEmailService`: `ConnectionString`, `SenderEmail`.
  - `WebAppConfigs`: Frontend Firebase config (`FirebaseApiKey`, `FirebaseAuthDomain`, `FirebaseProjectId`, etc.) and `IsComingSoonPageActive`.
  - `FirebaseConfig`: Backend JWT validation config (`TokenUri`, `Audience`, `ValidIssuer`).
- **`ConnectionStrings`**: Placeholders for `ModularNetConnectionString` (MySQL) and `RedisConnectionString` (Redis).
