Middleware components are classes that handle requests and responses, forming a pipeline to process incoming calls before they reach the controllers and after they leave.

# FirebaseAuthenticationMiddleware

This middleware is responsible for authenticating incoming requests based on a Firebase JWT (JSON Web Token) provided in the `Authorization` header. It validates the token using the Firebase Admin SDK and establishes an authenticated user principal for the current request context.

1.  **Intercepts Request:** Examines each incoming HTTP request.
2.  **Extracts Token:** Looks for an `Authorization` header and expects a value starting with `Bearer `. It extracts the token string that follows this prefix.
3.  **Verifies Token:** Uses the `FirebaseAuth.DefaultInstance.VerifyIdTokenAsync` method to validate the extracted token string against the configured Firebase project. This checks the token's signature, expiration, and issuer.
4.  **Establishes User Principal (On Success):**
    * If the token is successfully verified, it creates a `ClaimsIdentity` and `ClaimsPrincipal`.
    * It includes essential claims extracted from the verified Firebase token, such as the user's unique Firebase ID (`Uid`) mapped to `ClaimTypes.NameIdentifier`.
    * This `ClaimsPrincipal` is then assigned to the `HttpContext.User` property, making the user's identity available downstream to authorization middleware and controllers.
    * The raw, verified `FirebaseToken` object is also stored in `HttpContext.Items["User"]` for potential use later in the request pipeline.
5.  **Rejects Request (On Failure):**
    * If token verification fails (e.g., token is invalid, expired, signature mismatch, or header is missing/malformed), the middleware sets the HTTP response status code to `401 Unauthorized`.
    * It then short-circuits the request pipeline, preventing the request from proceeding further.
6.  **Calls Next Middleware:** If no `Authorization` header is found, or after successfully authenticating the user, it calls the next middleware component in the pipeline (`_next`).

This middleware is registered in `Program.cs` using `app.UseMiddleware<FirebaseAuthenticationMiddleware>()`, placed *before* routing and authorization middleware components (`UseRouting`, `UseAuthorization`) to ensure the user identity is established early in the pipeline.

# UserIdExtractionMiddleware

This middleware aims to efficiently retrieve the application's internal database User ID corresponding to the authenticated user (identified by their email from the token) and make it readily available via `HttpContext.Items`. It uses caching to optimize database lookups.

1.  **Injects Services:** Relies on Dependency Injection to get instances of `IUsersManager` (from Business Logic), `ITokenHelper` (from API Helpers), and `ICacheManager` (from Business Logic).
2.  **Extracts Email:** Uses the `ITokenHelper` to extract the user's email address from the claims associated with the current request's authenticated user (`HttpContext.User`, which should have been populated by earlier authentication middleware).
3.  **Checks Cache:** If an email is found:
    * It constructs a cache key (e.g., `user@example.com-userId`).
    * It attempts to retrieve the User ID from the configured cache (`ICacheManager.GetFromCache`) using `CacheType.InMemory`.
4.  **Database Lookup (Cache Miss):**
    * If the User ID is *not* found in the cache, it calls `IUsersManager.GetUserIdByEmail` to query the database for the user's internal ID based on their email.
    * Once retrieved, it stores the User ID in the cache (`ICacheManager.SaveInCache`) using the same key for subsequent requests, optimizing future lookups.
5.  **Stores User ID:** Whether retrieved from the cache or the database, the User ID is stored in the `HttpContext.Items` dictionary with the key `"UserId"`. This allows controllers or other services within the same request scope to easily access the internal User ID without needing to perform the lookup again.
6.  **Error Handling:** Includes a basic `try-catch` block (currently logs to console and re-throws).
7.  **Calls Next Middleware:** Proceeds to the next middleware in the pipeline (`_next`).

This middleware is registered in `Program.cs` using `app.UseMiddleware<UserIdExtractionMiddleware>()`. It should be placed *after* the authentication middleware (`FirebaseAuthenticationMiddleware` and/or the standard `UseAuthentication`) has run, ensuring that `HttpContext.User` and its claims are populated before this middleware attempts to extract the email.