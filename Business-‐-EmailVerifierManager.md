# Overview

The `EmailVerifierManager`, located in the `ModularNet.Business.Implementations` namespace, is responsible for handling the business logic associated with verifying a user's email address using a verification code. It implements the `IEmailVerifierManager` interface.

Its primary function is to take an encoded verification code (typically received by the user via email and submitted back to the application), decode and decrypt it, validate its contents and expiration, and update the corresponding user's status if the code is valid.

# Dependencies

This manager coordinates several services:

* `IEncryptManager`: Used to decrypt the verification code.
* `ILogger<EmailVerifierManager>`: For logging the verification process.
* `IAppSettingsManager`: To retrieve necessary application settings, specifically the encryption salt and initialization vector used for decryption.
* `IUsersManager`: To fetch user data (based on the decrypted email) and update the user's email verification status.

# Core Logic: `VerifyEmail()` Method

The manager exposes one main method:

* **`async Task<bool> VerifyEmail(string emailVerificationCode)`**:
    * **Purpose:** Validates the provided `emailVerificationCode` and marks the associated user's email as verified if the code is correct and not expired.
    * **Mechanism:**
        1.  **Decode:** The input `emailVerificationCode` (string) is decoded from Base64 into a byte array.
        2.  **Get Decryption Keys:** Retrieves the `EncryptionSalt` and `InitializationVector` from application settings via `_appSettingsManager`.
        3.  **Decrypt:** Uses `_encryptManager.Decrypt` to decrypt the byte array using the retrieved keys. The result is expected to be a plain text string.
        4.  **Parse Decrypted String:** The decrypted string is split using the `|` character as a delimiter. It expects exactly two parts:
            * Part 1: The user's `email` address.
            * Part 2: A string representation of the code's `codeExpirationDate`.
            * If the format is incorrect (not two parts), an exception is thrown.
        5.  **Convert Date:** The expiration date string is converted into a `DateTime` object.
        6.  **Find User:** Uses `_usersManager.GetUserByEmail` to retrieve the user record associated with the decrypted `email`. Throws an exception if the user is not found.
        7.  **Check Expiration:** Compares the `codeExpirationDate` with the current time (`DateTime.UtcNow`). If the current time is later than the expiration date, an "Code Expired" exception is thrown.
        8.  **Validate Code Match:** Compares the original, encoded `emailVerificationCode` (received as input) with the `EmailVerificationCode` stored in the retrieved `user` object. This confirms the submitted code matches the one generated and stored for this user.
        9.  **Update Status (On Success):** If the codes match and the code is not expired, it calls `_usersManager.SetUserEmailAsVerified`, passing the user's internal ID to update their status in the database.
        10. **Return `true`:** If the verification is successful, the method returns `true`.
        11. **Handle Mismatch/Failure:** If the codes do *not* match (step 8 fails), a generic exception ("Something went wrong...") is thrown.

# Assumptions

There is a corresponding process elsewhere in the application (e.g.: RegisterUserInModularNet) that:

1.  Generates a unique verification code containing the user's email and an expiration timestamp, formatted like `"user@example.com|YYYY-MM-DDTHH:MM:SSZ"`.
2.  Encrypts this formatted string using the same `EncryptionSalt` and `InitializationVector`.
3.  Encodes the resulting encrypted byte array into a Base64 string.
4.  Saves this Base64 encoded string to the `User.EmailVerificationCode` field in the database.
5.  Sends this Base64 encoded string to the user (e.g., via the `EmailServiceManager`).

# Role in ModularNet Architecture

Positioned in the **Business Logic layer**, `EmailVerifierManager` encapsulates the specific validation rules and workflow for email verification codes. It coordinates between encryption services, configuration, and user data management services to perform its task, abstracting this complexity from the API controller (`EmailVerifierController`) that calls it.