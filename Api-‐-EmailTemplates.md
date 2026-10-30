# Email Templates (`ModularNet.Api/EmailTemplates`)

HTML templates used by `EmailServiceManager` to compose transactional emails. Configured with `PreserveNewest` in `ModularNet.Api.csproj` so they are copied to the output directory at build time.

## Templates

- **`ConfirmYourEmail.html`**: Email verification template sent after registration. Replaces `{{link}}` with the verification URL.
- **`ResetPassword.html`**: Password reset template. Replaces `{{link}}` with the Firebase password reset URL.
