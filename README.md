# Bali Prompt Studio

A lightweight offline Android prompt library with 26 categories, Urdu/English category labels, search, favorites, and one-tap prompt copy. It requires no AI API, account, or backend.

## Android APK

Every push to `main` runs **Build Android APK** and uploads `BaliPromptStudio-debug-apk` from `app/build/outputs/apk/debug/app-debug.apk` as a GitHub Actions artifact.

## Google Play release

The `Google Play Signed AAB` workflow builds an Android App Bundle (`.aab`) after the signing secrets are configured in GitHub Actions. Required repository secrets:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Never commit the keystore or passwords to this repository. Keep an offline backup of the upload keystore and its passwords.
