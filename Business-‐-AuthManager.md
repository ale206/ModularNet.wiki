# `AuthManager` (`ModularNet.Business.Implementations`)

Implements `IAuthManager` and orchestrates authentication flows with Firebase, caching, email notifications, and user management. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `ILogger<AuthManager>`, `IAuthenticationService`, `IEmailServiceManager`, `ICacheManager`, `IUsersManager`, `IAppSettingsManager`

## Methods

- **`Task<string?> RegisterUserInFirebase(string email, string password)`**: Creates a user in Firebase via `_authenticationService.RegisterAsync` and returns the Firebase `Uid`.
- **`Task<string?> LoginUserInFirebase(string email, string password)`**: Retrieves the `FirebaseApiKey` from `_appSettingsManager` and authenticates via `_authenticationService.GetJwtTokenFromFirebaseAsync`.
- **`Task<bool> VerifyAuthenticationInFirebase(string accessToken)`**: Validates a Firebase JWT via `_authenticationService.VerifyAuthenticationInFirebase`.
- **`Task LogoutFromFirebase(string uId)`**: Revokes refresh tokens for `uId` via `_authenticationService.LogoutAsync`.
- **`Task ResetPasswordInFirebase(string email)`**: Generates a password reset link via `_authenticationService.GeneratePasswordResetLinkAsync` and sends the reset email via `_emailServiceManager.PreparePasswordResetEmailAndSend`.
- **`Task<IEnumerable<string>> GetProviders(string uid)`**: Returns linked authentication provider IDs for `uid`.
- **`Task ClearCache(string userId)`**: Removes `{userId}-psw` from the in-memory cache via `_cacheManager.RemoveFromCache`.
- **`Task<string> GetUserToken(string email)`**: Looks up the user via `_usersManager.GetUserByEmail` and generates a Firebase custom token for `user.UserOid`.
