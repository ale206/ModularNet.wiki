# `EmailVerifierController` (`ModularNet.Api.Controllers`)

Handles email verification requests.

**Dependencies:** `ILogger<EmailVerifierController>`, `IEmailVerifierManager`

## Endpoints

| Method & Route | Auth | Description |
|---|---|---|
| `POST /emailverifier/verify` | Public | Accepts `VerifyEmailRequest` (`EmailVerificationCode`), validates the code and marks the user's email as verified via `_emailVerifierManager.VerifyEmail`, returning `bool`. |
