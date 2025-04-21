# Overview

The `SecretsController` provides a secure endpoint for retrieving application secrets. It acts as an abstraction layer over the underlying secret management service (like Azure Key Vault), potentially adding caching for performance. Access to these secrets is tightly controlled.

It utilises the following injected services:

* `ILogger<SecretsController>`: For logging controller activity and errors.
* `ISecretsManager`: Provides the business logic interface for retrieving secrets, likely interacting with Azure Key Vault or a similar secure storage and handling caching.

**Important Attributes:**

* **`[Authorize]`**: Ensures that only authenticated users can access this controller.
* **`[RequiredScope("ModularNet.Api.Access")]`**: Further restricts access, requiring the authenticated user's token to possess the specific `ModularNet.Api.Access` scope. This uses `Microsoft.Identity.Web.Resource` for validation.
* **`[ApiExplorerSettings(IgnoreApi = true)]`**: This attribute hides the controller and its endpoints from Swagger/OpenAPI documentation. This is often done for sensitive endpoints or those not intended for general public API consumption.

## Endpoints

### 1. Get Secret

* **Route:** `GET /secrets`
* **Authorization:** Requires authentication and the `ModularNet.Api.Access` scope.
* **Purpose:** Retrieves the value of a specific secret based on the key provided.
* **Query Parameter:**
    * `key` (string): The name/identifier of the secret to retrieve. Passed in the query string (e.g., `/secrets?key=MySecretName`).
* **Logic:**
    1.  Receives the secret `key` from the query parameter.
    2.  Calls the `_secretsManager.GetSecretAndCacheIt` method, passing the requested `key`. This manager is responsible for securely fetching the secret value from the configured store (e.g., Azure Key Vault) and potentially caching it to reduce latency and cost on subsequent requests.
    3.  **If the secret is found:** The manager returns the secret value (string), and the controller responds with `200 OK`, including the secret value in the response body.
    4.  **If the secret is not found:** The manager returns `null`, and the controller responds with `204 No Content`.
    5.  If an error occurs during the retrieval process (e.g., connection issue with the vault, permission error), the exception is caught, logged, and the controller returns a `500 Internal Server Error`.
* **Response Codes:** 200 (with string body), 204, 401 (Unauthorized), 403 (Forbidden - missing scope), 500.