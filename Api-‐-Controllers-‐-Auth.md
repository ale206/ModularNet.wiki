# `AuthController` (`ModularNet.Api.Controllers`)

Handles user authentication, registration, token validation, and password reset endpoints.

**Dependencies:** `ILogger<AuthController>`, `IAuthManager`, `IUsersManager`, `IEncryptManager`

## Endpoints

| Method & Route | Auth | Description |
|---|---|---|
| `POST /auth/sign-up` | Public | Validates `TermsAccepted`, registers user in Firebase (`_authManager.RegisterUserInFirebase`), and creates or updates the local user via `_usersManager`. |
| `POST /auth/sign-in` | Public | Authenticates with Firebase (`_authManager.LoginUserInFirebase`), records login via `_usersManager.LoginUser`, and returns the JWT access token. |
| `POST /auth/verify-authentication` | Public | Validates a Firebase access token via `_authManager.VerifyAuthenticationInFirebase`. |
| `POST /auth/logout` | `[Authorize]` | Revokes Firebase refresh tokens (`_authManager.LogoutFromFirebase`) and clears cached user items (`_authManager.ClearCache`). |
| `POST /auth/external-provider-signin` | `[Authorize]` | Syncs or registers a user authenticated via an external Firebase provider (e.g. Google), enables the user, marks email verified, and records login. |
| `POST /auth/get-user-token` | Public (OneAccessCode) | Validates `OneAccessCode` via `_encryptManager.IsAccessCodeValid` and generates a Firebase custom token via `_authManager.GetUserToken`. |
| `POST /auth/reset-password` | Public (OneAccessCode) | Validates `OneAccessCode` via `_encryptManager.IsAccessCodeValid` and triggers password reset via `_authManager.ResetPasswordInFirebase`. |
