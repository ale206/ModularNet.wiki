# `AuthenticationService` (`ModularNet.Infrastructure.Implementations`)

Implements `IAuthenticationService` as the Infrastructure connector to Firebase Authentication (`FirebaseAuth.DefaultInstance` and `IJwtProvider`). Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IJwtProvider`

## Methods

- **`Task<string?> RegisterAsync(string email, string password)`**: Creates a user in Firebase via `FirebaseAuth.DefaultInstance.CreateUserAsync` and returns `Uid`.
- **`Task<string?> GetJwtTokenFromFirebaseAsync(string email, string password, string apiKey)`**: Delegates email/password sign-in token retrieval to `_jwtProvider.GetJwtTokenFromFirebase`.
- **`Task<bool> VerifyAuthenticationInFirebase(string accessToken)`**: Validates a Firebase ID token via `FirebaseAuth.DefaultInstance.VerifyIdTokenAsync`.
- **`Task LogoutAsync(string uid)`**: Revokes refresh tokens for `uid` via `FirebaseAuth.DefaultInstance.RevokeRefreshTokensAsync`.
- **`Task<string> GeneratePasswordResetLinkAsync(string email)`**: Generates a Firebase password reset link via `FirebaseAuth.DefaultInstance.GeneratePasswordResetLinkAsync`.
- **`Task<IEnumerable<string>> GetProviders(string uid)`**: Retrieves the user's linked provider IDs from `FirebaseAuth.DefaultInstance.GetUserAsync(uid)`.
