# ONEKIT APK cloud build (GitHub Actions)

This source package cannot compile APK locally in this workspace because Flutter/Android SDK are unavailable. This workflow uses GitHub-hosted runners.


## Steps
1. Create a GitHub repository and upload the contents of this ZIP to it (including the hidden `.github` folder).
2. Open the repository's **Actions** tab.
3. Choose **ONEKIT Android APK Build** and click **Run workflow**.
4. Wait for the workflow to finish successfully.
5. Open the completed run, scroll to **Artifacts**, and download **ONEKIT-APK**.
6. Extract the artifact ZIP to get `app-release.apk`; install it on your Android device.


The APK is not prebuilt or tested by this package. The artifact will only exist after a successful Actions run.
