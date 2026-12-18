# Firebase AI Logic setup for 5YD - Study

## Project separation

- `unique-mercury-g4cnq` remains the project for Firebase Authentication, Firestore account metadata, subscriptions, and daily usage counters.
- `fiveyd-study-ai` is a separate Firebase project used **only for Firebase AI Logic and App Check**. No study collection, recordings, or study files are stored there.
- The Android app initializes its Firebase AI client with the AI project's public Firebase configuration. Authentication and Firestore continue using the existing project configuration.

## Enabled services

The following APIs were enabled without changing billing:

- `firebasevertexai.googleapis.com` — Firebase AI Logic.
- `generativelanguage.googleapis.com` — Gemini Developer API provider.
- `firebaseappcheck.googleapis.com` — App Check.
- `playintegrity.googleapis.com` — production attestation.

The provider was initialized with:

```bash
FIREBASE_CLI_EXPERIMENTS=ailogic firebase ailogic:providers:enable gemini-developer-api --project fiveyd-study-ai
```

The AI Logic config was initialized through the supported `updateConfig` API. The Agent Platform provider, which requires Blaze billing, was not selected.

## App Check and API-key protection

- Firebase AI Logic App Check enforcement is enabled for `firebaseml.googleapis.com`.
- The Android Firebase API key is restricted to `firebasevertexai.googleapis.com`, `firebaseappcheck.googleapis.com`, and `playintegrity.googleapis.com`.
- `generativelanguage.googleapis.com` is **not** allowed on the client Firebase API key. Gemini calls go through Firebase AI Logic, not through a client-held Gemini key.
- Both debug and preview/release builds use Play Integrity; no debug-token provider is shipped in any app variant.
- The debug and preview Android apps are configured for off-Play distribution with `allowUnrecognizedVersion=true`, `MEETS_DEVICE_INTEGRITY`, and no `LICENSED` requirement. Their app IDs are selected per Gradle build type.
- The known GitHub/local debug signing SHA-256 fingerprints are registered for the debug app; Play Integrity accepts sideloaded versions by design.
- The preview signing keystore and its passwords are local-only files under `.tooling`, excluded from the source archive and reports.

## Verified live checks

- A direct Firebase AI Logic request returned `READY` using `gemini-3.8-flash`.
- The Firebase AI SDK, running in Android/Robolectric with a registered App Check debug token during verification, returned `READY`. That temporary debug token was revoked after the test.
- A valid App Check attestation was accepted with HTTP 200, and a Gemini request returned `READY` after restricting the Firebase API key.
- The current shipped debug and preview variants now use Play Integrity; no debug token is embedded or required.

The preview APK still needs a physical-device Play Integrity check. The local Robolectric test verifies the SDK/App Check/network path; it does not prove Play Integrity on a handset.

## Model and privacy

- The configured model is the stable `gemini-3.8-flash`, which was verified live. Another model was temporarily overloaded and was not used as the default.
- No Gemini API key, service-account key, password, or debug token is embedded in Android source.
- Audio is sent inline only when the user explicitly requests AI transcription; the app does not upload recordings for cloud storage or study synchronization.
