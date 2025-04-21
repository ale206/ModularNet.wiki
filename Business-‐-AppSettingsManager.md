# Overview

The `AppSettingsManager` class, located in the `ModularNet.Business.Implementations` namespace, plays a crucial role in the application's configuration strategy. It implements the `IAppSettingsManager` interface and acts as the central service for retrieving the `AppSettings` configuration object, ensuring that sensitive values are loaded securely, especially in non-development environments.

It coordinates configuration from various sources and integrates with the secrets management system.

## Dependencies

This manager relies on several services injected via its constructor:

* `IConfiguration`: Provides access to the application's composite configuration, built from sources like `appsettings.json`, environment-specific files, environment variables, etc.
* `IHostingEnvironment` (or `IWebHostEnvironment`): Allows the manager to determine the current runtime environment (e.g., Development, Staging, Production).
* `ISecretsManager`: An abstraction used to retrieve secrets securely from a vault (like Azure Key Vault).
* `ILogger<AppSettingsManager>`: Used for logging the manager's operations.

## Core Logic: `GetAppSettings()` Method

This is the primary method exposed by the manager. When other parts of the application need the `AppSettings`, they call this method. Its logic ensures appropriate values are returned based on the environment:

1.  **Load Base Configuration:** It starts by loading the entire "AppSettings" section from the `IConfiguration` service. This initial load reflects the standard ASP.NET Core configuration hierarchy (base file + environment file + environment variables, etc.).
2.  **Check Environment:** It checks if the current environment is `Development` using `_hostingEnvironment.IsDevelopment()`.
3.  **Development Environment Behavior:** If `IsDevelopment()` returns `true`:
    * The method returns the `AppSettings` object loaded directly from `IConfiguration` without modification. It assumes secrets for development are handled through other means (like .NET User Secrets).
4.  **Non-Development Environment Behavior (Staging, Production, etc.):** If `IsDevelopment()` returns `false`:
    * It takes the initially loaded `AppSettings` object.
    * It then **programmatically overrides** specific, predefined sensitive fields by fetching their values from the configured secret store using `_secretsManager.GetSecretAndCacheIt()`. The specific secrets fetched are identified by hardcoded keys:
        * `int-modularNetConfig-encryptionSalt` -> overrides `AppSettings.ModularNetConfig.EncryptionSalt`
        * `int-modularNetConfig-initializationVector` -> overrides `AppSettings.ModularNetConfig.InitializationVector`
        * `int-azureMailService-connectionString` -> overrides `AppSettings.AzureEmailService.ConnectionString`
        * `int-azureMailService-senderEmail` -> overrides `AppSettings.AzureEmailService.SenderEmail`
    * If `_secretsManager` cannot retrieve a secret (returns null), the corresponding field is set to an empty string.
    * The method returns the **modified `AppSettings` object**, now containing the securely fetched secrets in place of any placeholder values from configuration files.

## Role in Configuration Strategy

The `AppSettingsManager` implements a secure configuration pattern:

* It centralises the logic for accessing application settings.
* It enforces that sensitive production/staging configuration (like cryptographic keys, connection strings with credentials) is not read directly from configuration files or environment variables but is instead sourced from a secure location (Azure Key Vault via `ISecretsManager`).
* It clearly separates the handling of configuration based on the runtime environment.
* This allows `appsettings.json` to contain non-sensitive defaults or placeholders for secrets without exposing actual production credentials in source control.

## DI Registration

This service (`AppSettingsManager`) and its interface (`IAppSettingsManager`) are registered in the Dependency Injection container within `Program.cs`. Other services that need access to `AppSettings` can then inject `IAppSettingsManager`.