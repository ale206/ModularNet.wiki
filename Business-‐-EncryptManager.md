# `EncryptManager` (`ModularNet.Business.Implementations`)

Implements `IEncryptManager` for AES-256 encryption/decryption, PBKDF2 hashing, and verification code generation. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IAppSettingsManager`

## Methods

- **`Task<byte[]> Encrypt(string plaintext, string password, string initializationVector)`**: Encrypts `plaintext` with AES-256 using a PBKDF2-derived key (`SHA256`, 10,000 iterations) and a Base64 IV.
- **`Task<string> Decrypt(byte[] ciphertext, string password, string initializationVectorBase64)`**: Decrypts `ciphertext` with AES-256; wraps errors in `EncryptionException`.
- **`Task<string> GenerateEmailVerificationCode(string userEmail)`**: Encrypts `"{userEmail}|{expirationDate}"` (7-day expiry) using `AppSettings` encryption settings and returns Base64.
- **`Task<string> HashText(string textInClear)`**: Generates a 16-byte random salt + 20-byte PBKDF2 hash and returns Base64.
- **`Task<bool> VerifyHashedText(string textInClear, string savedHashedText)`**: Verifies `textInClear` against a Base64 salt+hash produced by `HashText`.
- **`Task<bool> IsAccessCodeValid(string accessCode)`**: Decrypts a "OneAccessCode" timestamp and checks that it is within 1 minute of `DateTime.UtcNow`.
- **`Task<string> GenerateInitializationVector()`**: Generates a cryptographically random 16-byte IV as Base64.
