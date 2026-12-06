# MathPilot (Android 10–16)

MathPilot is an offline arithmetic helper with a Rust calculation engine and an Android
Accessibility Service. It reads text exposed by the foreground app's accessibility tree,
recognizes simple arithmetic questions and A/B/C/D choices, then can select the matching
choice after the user enables the service and turns on Auto-select.

## Important limitations

- This first implementation reads **accessibility text**, not arbitrary pixels. If the target
  app draws its question as a bitmap/canvas or does not expose answer controls to accessibility,
  MathPilot cannot read or tap those elements.
- Android 10–16 support is configured with minSdk 29 / compileSdk 36. Test on each device.
- The app does not interact with advertisements.
- Use only in apps where automation is permitted. Do not use during graded tests or assessments.
- The native Rust library is configured for `arm64-v8a`.

## Requirements to build

- Android Studio with Android SDK Platform 36 and Android NDK installed
- JDK 17+
- Rust toolchain
- `cargo-ndk` (`cargo install cargo-ndk`)
- Android NDK environment variable `ANDROID_NDK_HOME`

## Build

From the project root:

```bash
cargo ndk -t arm64-v8a -p 29 -- build --manifest-path rust-core/Cargo.toml --release
mkdir -p app/src/main/jniLibs/arm64-v8a
cp rust-core/target/aarch64-linux-android/release/libmathpilot_core.so app/src/main/jniLibs/arm64-v8a/libmathpilot_core.so
./gradlew assembleDebug
```

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, configure signing in Android Studio and run `assembleRelease`.

## Permissions / setup

1. Install the APK.
2. Open MathPilot and tap **Open Accessibility Settings**.
3. Enable MathPilot in Android Accessibility settings.
4. Return to MathPilot and enable **Auto-select**.
5. Open a permitted practice app containing plain text arithmetic and choices.

The service only acts when Auto-select is enabled. A short cooldown prevents repeated taps.


## Build from an Android phone with GitHub Actions

A workflow is included at `.github/workflows/android-apk.yml`.

1. Create a GitHub repository with the `main` branch.
2. Upload the **contents** of this project into the repository, preserving folders
   (especially `.github/workflows/` and `rust-core/`).
3. Open the repository's **Actions** tab.
4. Select **Build MathPilot APK** and tap **Run workflow** (or push to `main`).
5. When the run completes, open it and download the `MathPilot-debug-APK` artifact.
6. Extract the artifact ZIP and install `app-debug.apk`. Android may ask you to allow
   installation from your browser or file manager.

The workflow builds an ARM64 debug APK. GitHub's web uploader on a phone may not
preserve a folder tree conveniently; if that happens, use GitHub's web editor or
Codespaces to add the project files and workflow with their exact paths.
