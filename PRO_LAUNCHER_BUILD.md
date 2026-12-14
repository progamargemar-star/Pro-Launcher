# Build Pro Launcher APK from an Android phone

This source tree includes the `android` GitHub Actions workflow. The phone is used to manage the repository and download the finished APK; GitHub's cloud runner installs Rust, Java, Android SDK and NDK and performs the build.

## 1. Put the extracted source in your GitHub repository

1. Download `pro-launcher-custom-source.zip` and extract it with a file manager such as ZArchiver.
2. Create a **public** GitHub repository for the fork. Public source is required if you distribute a build under the Starling Additional Terms.
3. Upload the *contents* of the extracted `starling-starling` folder to the repository root. Do not upload only the ZIP file.
4. Commit the uploaded files to the repository's default branch.

For a large source tree, use Termux with Git rather than uploading thousands of files one by one. Keep the `LICENSE`, `.github/workflows/`, `launcher/`, `crates/`, `packaging/` and all other source folders intact.

## 2. Run the Android build

1. Open your repository on GitHub in a browser.
2. Open **Actions** and enable workflows if GitHub asks.
3. Choose the **android** workflow.
4. Tap **Run workflow**, select your branch, and run it.
5. Wait for the four ABI jobs to finish. The workflow creates artifacts named `pro-launcher-apk-arm64-v8a`, `pro-launcher-apk-armeabi-v7a`, `pro-launcher-apk-x86`, and `pro-launcher-apk-x86_64`.
6. Download `pro-launcher-apk-arm64-v8a` for most modern 64-bit Android phones. Extract the downloaded artifact ZIP and install the `.apk` inside.

The fork's workflow does not publish an upstream Starling release. It only creates downloadable build artifacts in your repository's Actions run.

## 3. First install and signing

A fork build uses its own Android application ID (`com.prolauncher.minecraft`) and does not replace the official Starling app. GitHub Actions uses a test/debug signing key unless you separately configure a release key. Keep your signing key private and backed up; future updates must be signed with the same key.

## What was customized

- Android app label and APK filename: Pro Launcher.
- Android application ID: `com.prolauncher.minecraft`.
- Launcher home: dark gradient panel with layered glowing orbs for a 3D-inspired look.
- New Pro Launcher app icon.
- Optional upstream Discord, sponsor, website, roadmap, documentation and official-server links are disabled locally, and the app no longer fetches those optional links from the upstream server.
- Required attribution remains in Settings > About and the upstream licence/notice is packaged inside the APK.

The game engine, Java bridge package names, Starling data-folder compatibility and `.starling` file format are intentionally not renamed. Changing those internal identifiers would risk breaking the app or existing data.

## Build status

This archive has been checked for ZIP integrity, Python syntax, JSON, XML and icon dimensions. A full Android APK build has **not** been run in this workspace; use the GitHub Actions steps above to compile it. If the workflow reports a build error, share the log and the failing step.
