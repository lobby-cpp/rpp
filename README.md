# LobbySignals

Android MTN Ghana USSD menu automation project.

## Build the APK

This repository uses GitHub Actions to build a debug APK in the cloud. Open the **Actions** tab, run **Build Lobby Signals APK**, then download the `LobbySignals-debug-apk` artifact from the completed run.

The source project is packaged in `LobbySignals_GitHub_Ready.zip`; the workflow extracts it before building. Android Studio is not required.

**Safety:** the app does not enter a Mobile Money PIN or approve a payment. Any payment prompt must be reviewed and approved manually.

**Testing note:** USSD accessibility behavior depends on the handset and carrier. The project has not yet been verified on every MTN device.