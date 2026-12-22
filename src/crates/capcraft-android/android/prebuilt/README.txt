Prebuilt Rust output (android/prebuilt/), so Android Studio on Windows can Build and Run
without cargo, FFmpeg or bash.

Two ways to fill it:
1. GitHub Actions: run the Release workflow (manual), download the artifact "prebuilt-rust",
   and unzip it here. It must contain jniLibs/arm64-v8a/libcapcraft_android.so and kotlin/.
2. WSL/Linux: after ./gradlew assembleDebug there, copy
     app/build/generated/rustJniLibs/debug/arm64-v8a  ->  prebuilt/jniLibs/arm64-v8a
     app/build/generated/uniffi/debug                 ->  prebuilt/kotlin

When prebuilt/jniLibs/arm64-v8a/libcapcraft_android.so exists, Gradle uses it and skips cargo.
Refresh it after any change under src/ (Rust). Changes only in Kotlin or Compose need nothing.
Files here are ignored by git (see android/.gitignore), except this README.
