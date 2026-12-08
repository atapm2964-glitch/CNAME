# Ata AI 8 Android shell

This module packages the dependency-free `index.html` control room as an offline Android APK using a small native WebView shell. No API key or provider secret is included in the APK.

## Build locally

From this directory, with Java 17, Android SDK platform 35 and Gradle 8.9+ installed:

```bash
gradle :app:assembleDebug
```

The web UI is copied automatically into `app/src/main/assets/index.html` during `preBuild`. The debug APK is written to:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Release signing

The generated debug APK is for preview/testing. A production release needs a private keystore and should be signed in CI or a secure release environment; do not commit the keystore or API secrets.
