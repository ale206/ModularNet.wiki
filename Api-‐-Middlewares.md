# Middlewares (`ModularNet.Api.Middlewares`)

## `FirebaseAuthenticationMiddleware`

Validates incoming Bearer JWTs using `FirebaseAuth.DefaultInstance.VerifyIdTokenAsync`:
1. Extracts the token from the `Authorization: Bearer <token>` header.
2. On valid token: sets `HttpContext.User` (`ClaimsPrincipal` with `Uid`) and stores the verified `FirebaseToken` in `HttpContext.Items["User"]`.
3. On invalid token: returns `401 Unauthorized` and short-circuits the pipeline.

## `UserIdExtractionMiddleware`

Resolves the internal `Guid` User ID for the authenticated request and stores it in `HttpContext.Items["UserId"]`:
1. Uses `ITokenHelper.GetEmailFromToken` to get the authenticated user's email.
2. Checks the in-memory cache (`{email}-userId`) via `ICacheManager`.
3. On cache miss, queries `IUsersManager.GetUserIdByEmail(email)` and caches the result.
4. Stores the resolved `Guid` in `HttpContext.Items["UserId"]` for downstream controllers.
