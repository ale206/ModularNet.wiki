# `modularnet-firebase-adminsdk-dev.json` (`ModularNet.Api`)

Placeholder Google Cloud Service Account key file used **only in the `Development` environment** to initialize `FirebaseApp` in `Program.cs`.

- In **Development**, `Program.cs` loads credentials via `GoogleCredential.FromFile("modularnet-firebase-adminsdk-dev.json")`.
- In **non-Development environments**, `Program.cs` loads the service account JSON from the `FIREBASE_ADMIN_SDK` environment variable via `GoogleCredential.FromJson(firebaseAdminSdkJson)`.
- Never commit real service account private keys to source control.
