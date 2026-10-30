# `EmailServiceManager` (`ModularNet.Business.Implementations`)

Implements `IEmailServiceManager` to compose HTML emails, log them in the database, and send them via Azure Communication Services. Registered in `BusinessServiceRegistration.cs`.

**Dependencies:** `IAppSettingsManager`, `IEmailServiceRepository`, `ILogger<EmailServiceManager>`

## Methods

- **`Task<EmailClient> GetEmailClient()`**: Instantiates an Azure `EmailClient` using `AppSettings.AzureEmailService.ConnectionString`.
- **`Task<string?> SendEmail(NewModularNetEmail newModularNetEmail)`**: Returns `null` if `IsEmailServiceEnabled` is `false`; otherwise saves the email record via `_emailServiceRepository.SaveEmail`, sends it via `EmailClient.SendAsync`, updates the record with the provider `messageId` via `_emailServiceRepository.UpdateEmailWithMessageId`, and returns `messageId`.
- **`Task PrepareEmailVerificationEmailAndSend(string userEmail, string emailVerificationCode)`**: Populates `EmailTemplates/ConfirmYourEmail.html` with the verification URL and dispatches via `SendEmail`.
- **`Task PreparePasswordResetEmailAndSend(string email, string passwordResetLink)`**: Populates `EmailTemplates/ResetPassword.html` with the reset link and dispatches via `SendEmail`.
