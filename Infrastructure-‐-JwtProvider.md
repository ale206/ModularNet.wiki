# `JwtProvider` (`ModularNet.Infrastructure.Implementations`)

Implements `IJwtProvider` to authenticate users with email and password against the Firebase Identity Toolkit REST API. Registered via `AddHttpClient<IJwtProvider, JwtProvider>` in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `HttpClient`

## Methods

- **`Task<string?> GetJwtTokenFromFirebase(string email, string password, string apiKey)`**: Sends a `POST` request to `https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key={apiKey}` with `email`, `password`, and `returnSecureToken = true`, deserializes the response, and returns `IdToken`.
