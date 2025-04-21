# Overview

The `EmailServiceRepository`, part of the `ModularNet.Infrastructure.Implementations` namespace, is the data access component responsible for interacting with the database regarding records of emails sent by the application. It implements the `IEmailServiceRepository` interface.

Its main functions include saving details of emails before they are sent, updating records with message IDs received from the email provider, and updating records with delivery status information.

# Dependencies

This repository relies on the following injected services:

* `IDbConnectionFactory`: Used to obtain database connections and connection strings.
* `ILogger<EmailServiceRepository>`: For logging repository operations.

# Responsibilities & Methods

### `async Task SaveEmail(ModularNetEmail modularNetEmail, bool saveHtml = true)`

* **Purpose:** Inserts a new record into the `email` database table to log an email that is being processed for sending.
* **Mechanism:**
    1. Retrieves the database connection string using `_dbConnectionFactory`.
    2. Defines a raw SQL `INSERT` statement for the `email` table, including columns like `id`, `subject`, `plain_text`, `html`, `sender_email`, `email_recipients`, `email_importance`, `is_enabled`, and `created_on`.
    3. Obtains a database connection via `_dbConnectionFactory`.
    4. Executes the `INSERT` command using **Dapper**'s `ExecuteAsync` method.
    5. Maps data from the input `ModularNetEmail` object to the SQL parameters. Note that `email_recipients` is populated from `modularNetEmail.EmailRecipientsJson`, and `email_importance` from `modularNetEmail.ImportanceValue`.
    6. The `html` content is saved conditionally based on the `saveHtml` flag (default is true).
    7. Sets `is_enabled` to `1` and `created_on` to the current UTC time.

### `async Task UpdateEmailWithMessageId(Guid emailId, string messageId)`

* **Purpose:** Updates an existing email record in the database, typically after the email has been successfully accepted by the sending provider (like Azure Communication Services), to store the provider's unique `messageId`.
* **Mechanism:**
    1. Retrieves the connection string.
    2. Defines a raw SQL `UPDATE` statement targeting the `email` table. It sets the `message_id` and updates the `modified_on` timestamp for the record matching the given `emailId`.
    3. Obtains a database connection.
    4. Executes the `UPDATE` command using Dapper's `ExecuteAsync`, passing the `emailId`, `messageId`, and current UTC time as parameters.

### `async Task UpdateEmailStatus(Guid emailId, string sendStatusJson)`

* **Purpose:** Updates an existing email record with delivery status information, likely received asynchronously from the email provider (e.g., via webhooks).
* **Mechanism:**
    1. Retrieves the connection string.
    2. Defines a raw SQL `UPDATE` statement for the `email` table. It sets the `send_status` column (presumably storing status details as JSON or text) and updates the `modified_on` timestamp for the record matching the `emailId`.
    3. Obtains a database connection.
    4. Executes the `UPDATE` command using Dapper's `ExecuteAsync`, passing the `emailId`, the `sendStatusJson` string, and the current UTC time.

# Role in ModularNet Architecture

As a component of the **Infrastructure layer**, the `EmailServiceRepository`:

* Implements the `IEmailServiceRepository` contract, handling the specific database operations for email records.
* Encapsulates SQL queries and database interactions, abstracting persistence details from the Business Logic layer (`EmailServiceManager`).
* Utilizes `IDbConnectionFactory` for consistent database connection handling.