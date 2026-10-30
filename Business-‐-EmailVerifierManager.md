# `EmailVerifierManager` (`ModularNet.Business.Implementations`)

Implements `IEmailVerifierManager` to validate encrypted email verification codes. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IEncryptManager`, `ILogger<EmailVerifierManager>`, `IAppSettingsManager`, `IUsersManager`

## Methods

- **`Task<bool> VerifyEmail(string emailVerificationCode)`**:
  1. Base64-decodes and decrypts `emailVerificationCode` using `EncryptionSalt` and `InitializationVector` from `_appSettingsManager` via `_encryptManager.Decrypt`.
  2. Parses `{email}|{expirationDate}` from the decrypted payload.
  3. Verifies the user exists (`_usersManager.GetUserByEmail`), the code has not expired, and the code matches `user.EmailVerificationCode`.
  4. Marks the user's email as verified via `_usersManager.SetUserEmailAsVerified(user.Id)` and returns `true`.
