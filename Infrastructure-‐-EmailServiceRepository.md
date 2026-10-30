# `EmailServiceRepository` (`ModularNet.Infrastructure.Implementations`)

Implements `IEmailServiceRepository` to store and update sent email records in the `email` MySQL table using Dapper. Registered in `InfrastructureServiceRegistration.cs`.

**Dependencies:** `IDbConnectionFactory`, `ILogger<EmailServiceRepository>`

## Methods

- **`Task SaveEmail(ModularNetEmail modularNetEmail, bool saveHtml = true)`**: Inserts a new email record into the `email` table prior to sending.
- **`Task UpdateEmailWithMessageId(Guid emailId, string messageId)`**: Updates `message_id` and `modified_on` for `emailId` after the provider accepts the message.
- **`Task UpdateEmailStatus(Guid emailId, string sendStatusJson)`**: Updates `send_status` and `modified_on` for `emailId`.
