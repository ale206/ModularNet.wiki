# Overview

This file is a **Google Cloud Service Account Key** file. Its primary purpose is to allow the backend application (`ModularNet.Api`) to authenticate with Google Cloud and Firebase services using its own identity, granting it **administrative privileges** to interact with your Firebase project (`modularnet`).

This allows the backend to perform actions such as:

* Verifying user ID tokens received from clients.
* Managing Firebase Authentication users programmatically (e.g., creating users, disabling users, setting custom claims - although user creation seems handled directly by Firebase Auth in `AuthController`).
* Interacting with other Firebase services like Firestore, Realtime Database, or Cloud Storage (if the service account has permissions).

**Crucially, the `-dev.json` suffix indicates this specific file is intended ONLY for the LOCAL DEVELOPMENT environment.**

## File Content Explained

The JSON file contains the following key fields:

* **`type`**: Always `"service_account"` for this type of key.
* **`project_id`**: Identifies the target Firebase/Google Cloud project (`"modularnet"`).
* **`private_key_id`**: A unique identifier for the private key below.
* **`private_key`**: (**EXTREMELY SENSITIVE**) The PEM-encoded private key associated with the service account. This key is used cryptographically to prove the backend application's identity when communicating with Google APIs. Treat this like a root password.
* **`client_email`**: The email address uniquely identifying this service account within Google Cloud IAM (e.g., `firebase-adminsdk-xxxx@modularnet.iam.gserviceaccount.com`). This account needs appropriate IAM roles assigned within your Google Cloud project to access the required Firebase resources.
* **`client_id`**: A unique numeric ID for the service account.
* **`auth_uri`**, **`token_uri`**: Standard Google OAuth 2.0 endpoint URLs used by the SDK for authentication.
* **`auth_provider_x509_cert_url`**, **`client_x509_cert_url`**: URLs pointing to Google's public certificates, used by the SDK to verify the authenticity of tokens received from Google.
* **`universe_domain`**: Specifies the Google Cloud universe, typically `"googleapis.com"`.

## Usage in ModularNet.Api

As seen in `Program.cs`, this file is loaded **only when the application runs in the `Development` environment**:

```csharp
// Inside ConfigureServices, within the IsDevelopment() block:
FirebaseApp.Create(
    new AppOptions
    {
        Credential = GoogleCredential.FromFile("modularnet-firebase-adminsdk-dev.json") // Adjusted filename
    });