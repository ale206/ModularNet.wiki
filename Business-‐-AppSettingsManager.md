# `AppSettingsManager` (`ModularNet.Business.Implementations`)

Implements `IAppSettingsManager` and provides environment-aware access to `AppSettings`. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IAppSettingsRepository`, `IHostingEnvironment`, `ISecretsManager`, `ILogger<AppSettingsManager>`

## Methods

- **`Task<AppSettings> GetAppSettings()`**:
  1. Loads the base `AppSettings` via `_appSettingsRepository.GetAppSettings()`.
  2. In `Development`, returns the loaded settings directly.
  3. In non-Development environments, overrides sensitive properties (`EncryptionSalt`, `InitializationVector`, `AzureEmailService.ConnectionString`, `AzureEmailService.SenderEmail`) with values retrieved from Azure Key Vault via `_secretsManager.GetSecretAndCacheIt`.
