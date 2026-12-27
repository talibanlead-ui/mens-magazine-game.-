# Men's Magazine — GitHub Android build

## Build APK with GitHub Actions

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository (keep `.github/workflows/android.yml`).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and click **Run workflow**. A push to `main` also starts a build.
5. When the workflow succeeds, open its run and download the artifact named **mens-magazine-debug-apk**.
6. Extract the artifact; it contains `app-debug.apk`.

This produces a **debug APK** for testing, not a Play Store release. For a signed release APK/AAB, create a signing key and configure GitHub repository secrets before adding a release-signing workflow.

The project wraps the existing HTML prototype using Capacitor 6. Android project files are generated in the GitHub runner during the workflow.
