# `SecretsController` (`ModularNet.Api.Controllers`)

Retrieves secrets via `ISecretsManager` (hidden from Swagger via `[ApiExplorerSettings(IgnoreApi = true)]`).

**Dependencies:** `ILogger<SecretsController>`, `ISecretsManager`

## Endpoints

| Method & Route | Auth | Description |
|---|---|---|
| `GET /secrets?key={key}` | `[Authorize]`, `[RequiredScope("ModularNet.Api.Access")]` | Retrieves and caches the secret for `key` via `_secretsManager.GetSecretAndCacheIt`. Returns `200 OK` with value or `204 No Content`. |
