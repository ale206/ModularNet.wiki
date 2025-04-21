To maintain a consistent look and feel for emails and to separate content from logic, the application uses basic HTML files stored within the project structure (in the `EmailTemplates` folder). These files contain the base HTML structure for different email types.

Specific dynamic content (like user-specific links or names) is inserted into these templates at runtime by replacing predefined placeholder strings. This process is handled within service classes in the Business Logic layer, such as the `EmailServiceManager`.

## Templating Mechanism

The core mechanism is in the `EmailServiceManager.PrepareEmailVerificationEmailAndSend` method.

The following HTML templates are currently used:

* **`ConfirmYourEmail.html`**
    * **Purpose:** Used to send email verification links when a user signs up or changes their email address.
    * **Placeholders:** Contains `{{link}}` which is replaced by the verification link.
    * *Content:*
        ```html
        <html>
        <head></head>
        <body>
        <h1>Confirm Your Email</h1>
        <p>Click the button below to confirm your email address:</p>
        <a href="{{link}}" class="button">Confirm Email</a>
        </body>
        </html>
        ```

* **`ResetPassword.html`**
    * **Purpose:** Used to send password reset links when a user requests a password reset.
    * **Placeholders:** Contains `{{link}}` which is replaced by the password reset link.
    * *Content:*
        ```html
        <html>
        <head></head>
        <body>
        <h1>Reset Your Password</h1>
        <p>Click the button below to reset your password:</p>
        <a href="{{link}}" class="button">Reset Password</a>
        </body>
        </html>
        ```

*(Other templates can be added following the same pattern as needed.)*

## Location & Configuration

* These HTML template files reside in the `EmailTemplates` folder within the project structure.
* It's important that these files are included in the build output so they can be found at runtime. Ensure the "Copy to Output Directory" property for these files is set appropriately (e.g., "Copy if newer" or "Copy always") in the project file (`.csproj`).

* The current mechanism uses simple string replacement. For more complex templating logic (loops, conditionals), consider using dedicated templating engines.
* Email subjects and potentially other static text within the emails are currently hardcoded but marked with a TODO to be potentially fetched from a database or configuration source in the future, allowing for easier modification and internationalisation.