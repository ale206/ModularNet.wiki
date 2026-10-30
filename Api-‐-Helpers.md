# API Helpers (`ModularNet.Api.Helpers`)

## `ITokenHelper` & `TokenHelper`

Extracts user claims from the validated Firebase token stored in `HttpContext.Items["User"]` by `FirebaseAuthenticationMiddleware`. Registered as Scoped in `ApiServiceRegistration.cs`.

### Methods

- **`string? GetEmailFromToken(HttpContext context)`**: Reads `HttpContext.Items["User"]` as a `FirebaseToken` and returns the `"email"` claim value, or `null` if not present. Used by `UserIdExtractionMiddleware`.
