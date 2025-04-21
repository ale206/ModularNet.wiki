Helpers typically provide specific, reusable utility functions focused on API-level concerns, injected via Dependency Injection where needed.

# ITokenHelper Interface

Defines a contract for services responsible for extracting specific information from authentication tokens available within the current `HttpContext`. This abstraction allows components that need token information (like middleware) to depend on the interface rather than a specific implementation.

# TokenHelper Class

This class provides the concrete implementation of the `ITokenHelper` interface. Its specific responsibility is to extract the user's email address from a `FirebaseToken` object, which is assumed to have been previously validated and stored in the `HttpContext.Items` collection by the `FirebaseAuthenticationMiddleware`.

### `GetEmailFromToken`

1.  **Access `HttpContext.Items`:** Attempts to retrieve an object from the `HttpContext.Items` dictionary using the key `"User"`.
2.  **Verify Token Type:** Checks if the retrieved object exists and is specifically a `FirebaseToken` instance. This relies on the `FirebaseAuthenticationMiddleware` having stored the verified token using this key.
3.  **Access Claims:** If a valid `FirebaseToken` is found, it accesses the `Claims` dictionary contained within the token object.
4.  **Find Email Claim:** It searches within the claims for an entry where the key is exactly `"email"`.
5.  **Extract Value:** If the `"email"` claim is found, its associated value is retrieved and converted to a string.
6.  **Return Result:** The extracted email string is returned. If the `"User"` item doesn't exist in `HttpContext.Items`, is not a `FirebaseToken`, or the token does not contain an `"email"` claim, the method returns `null`.

### Usage & Registration

* This implementation is designed to work in conjunction with the `FirebaseAuthenticationMiddleware`, which populates `HttpContext.Items["User"]` with the verified `FirebaseToken`.
* It is registered as a Scoped service in `Program.cs`'s dependency injection setup (e.g., `services.AddScoped<ITokenHelper, TokenHelper>();`).
* `UserIdExtractionMiddleware` inject `ITokenHelper` via its constructor to utilize its functionality for retrieving the user's email from the token context.