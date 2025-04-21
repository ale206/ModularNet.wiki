# Overview

The `SecretsRepository`, located in the `ModularNet.Infrastructure.Implementations` namespace, is responsible for interacting directly with **Azure Key Vault** to retrieve application secrets. It implements the `ISecretsRepository` interface, providing a concrete way to fetch sensitive configuration values stored securely in Azure.

# Dependencies

This repository relies on the following injected services:

* `IConfiguration`: Used to read configuration values, specifically the Azure Key Vault URI from the `AppSettings` section during construction.
* `ILogger<SecretsRepository>`: For logging repository operations and potential errors.

# Constructor Logic

* The constructor retrieves the `AppSettings` section directly from `IConfiguration` to get the `KeyVault.VaultUri`.
* *(Note: A `//TODO` comment in the code suggests this direct configuration access might be refactored later, potentially to align with how `AppSettingsManager` retrieves settings in the Business layer).*

# Responsibilities & Methods

### `async Task<string?> GetSecret(string secretName)`

* **Purpose:** Fetches the value of a specific secret from the configured Azure Key Vault.
* **Mechanism:**
    1.  **Instantiate `SecretClient`:** Creates a new instance of `Azure.Security.KeyVault.Secrets.SecretClient` from the Azure SDK.
        * It uses the `VaultUri` obtained from `_appSettings.KeyVault.VaultUri` during construction.
        * It uses `Azure.Identity.DefaultAzureCredential` for authentication. `DefaultAzureCredential` is a key part of the Azure Identity library that simplifies authentication by trying multiple credential sources in a predefined order (e.g., environment variables, Managed Identity when deployed to Azure services like App Service or VMs, Visual Studio credentials, Azure CLI credentials, etc.). This allows the same code to work in local development and various Azure deployment scenarios without modification, provided the relevant identity (developer, Managed Identity) has been granted "Get Secret" permissions on the target Key Vault.
    2.  **Fetch Secret:** Calls the asynchronous `secretClient.GetSecretAsync(secretName)` method to retrieve the secret from Azure Key Vault using the provided `secretName`.
    3.  **Error Handling:** A `try-catch` block specifically handles potential exceptions during the `GetSecretAsync` call (e.g., secret not found, network issues, authentication/authorization failures). If an exception occurs, a new exception is thrown, wrapping the original `InnerException`.
    4.  **Return Value:** If the secret is retrieved successfully, the method returns the `Value` property of the `KeyVaultSecret` object. If the secret retrieval fails in Key Vault (and throws), an exception is propagated. If the secret exists but has no value (unlikely), it could potentially return null or empty string depending on Key Vault behavior, which the method handles by returning `string?`.

### `SetSecret(string secretName, string secretValue)` (Commented Out)

* The code includes a commented-out method `SetSecret`.
* If uncommented, its purpose would be to **set or update** a secret's value within the Azure Key Vault instance using `secretClient.SetSecretAsync`.
* This functionality is currently inactive in the repository.

# Technology

* **Azure SDK:** Utilizes the `Azure.Security.KeyVault.Secrets` and `Azure.Identity` NuGet packages for interacting with Azure Key Vault.
* **Authentication:** Leverages `DefaultAzureCredential` for seamless authentication across different environments.

# Role in ModularNet Architecture

As part of the **Infrastructure layer**, the `SecretsRepository`:

* Implements the `ISecretsRepository` contract, providing the concrete logic for Azure Key Vault interaction.
* Encapsulates the details of using the Azure SDK (`SecretClient`) and authentication (`DefaultAzureCredential`).
* Abstracts the underlying secret storage mechanism away from the Business Logic layer components that consume secrets (like `SecretsManager` and `AppSettingsManager`).