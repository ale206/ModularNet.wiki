# Overview

The `JwtProvider` class, located in the `ModularNet.Infrastructure.Implementations` namespace, is a specialized service responsible for obtaining a Firebase ID Token (JWT) by interacting directly with the **Firebase Authentication REST API**. It implements the `IJwtProvider` interface.

Its specific function is to handle the email/password sign-in flow via HTTP request, distinct from operations performed using the Firebase Admin SDK (which are typically handled by `AuthenticationService`).

# Dependencies

* `HttpClient`: An instance of `HttpClient` injected via the constructor. This client is pre-configured (usually during Dependency Injection setup in `Program.cs` using `AddHttpClient`) with the base address or other settings required to communicate with the Firebase REST API endpoint.

# Core Logic & Methods

### `async Task<string?> GetJwtTokenFromFirebase(string email, string password, string apiKey)`

* **Purpose:** Authenticates a user against the Firebase Authentication REST API using their email and password, then extracts and returns the Firebase ID Token (JWT) from the response.
* **Mechanism:**
    1.  **Construct Request:** Creates an anonymous object containing the user's `email`, `password`, and a flag `returnSecureToken = true` (required by the Firebase API to include the ID token in the response).
    2.  **Construct URL:** Builds the target Firebase REST API endpoint URL for email/password sign-in (`https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword`) and appends the provided Firebase Web `apiKey` as a query parameter.
    3.  **Send HTTP POST Request:** Uses the injected `_httpClient`'s `PostAsJsonAsync` extension method (from `System.Net.Http.Json`) to send the request object (serialized as JSON) to the target URL using an HTTP POST method.
    4.  **Read Response Body:** Reads the content of the HTTP response as a string.
    5.  **Deserialize Response:** Deserializes the JSON response string into the private `AuthToken` class using **Newtonsoft.Json** (`JsonConvert.DeserializeObject<AuthToken>`). The `AuthToken` class models the expected fields in the Firebase response.
    6.  **Extract Token:** Accesses the `IdToken` property from the deserialized `AuthToken` object.
    7.  **Return Token:** Returns the extracted `IdToken` string. If the process fails (e.g., invalid credentials result in an error response, deserialization fails), the behavior might depend on how `PostAsJsonAsync` and `JsonConvert.DeserializeObject` handle errors; it could potentially return `null` or throw an exception.

### `AuthToken` Inner Class

* A private nested class used to define the structure for deserializing the JSON response from the Firebase REST API. It includes properties like `kind`, `localId`, `email`, `displayName`, `idToken`, `refreshToken`, and `expiresIn`. *(Note: It uses `System.Text.Json.Serialization.JsonPropertyName` attributes, but the code currently uses `Newtonsoft.Json` for deserialization, so these specific attributes might not be actively used unless Newtonsoft.Json is configured to respect them. This is a minor inconsistency.)*

# Role in ModularNet Architecture

Located in the **Infrastructure layer**, the `JwtProvider`:

* Implements the `IJwtProvider` contract, handling a specific external HTTP interaction.
* Encapsulates the details of calling the Firebase Authentication **REST API** for password-based sign-in. This is separate from `AuthenticationService` which primarily uses the Firebase Admin SDK.
* Provides the JWT retrieval functionality needed by the `AuthManager` in the Business Logic layer.