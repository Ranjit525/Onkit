# ONEKIT Build 0.1 — Source Repair Package
Based on uploaded Phase 8.4 source. Includes conventional `lib/main.dart`, corrected `pubspec.yaml`, search, favorites persistence, history page, clear history, and copy-result wired to clipboard plus history. Existing calculators, converters, and date tools are retained.

## Build on Android (computer with Flutter SDK)
```bash
flutter create . --platforms=android --project-name=onekit
flutter pub get
flutter analyze
flutter build apk --debug
```
APK output if successful: `build/app/outputs/flutter-apk/app-debug.apk`

**Verification:** Not compiled or device-tested here because Flutter and Android SDK are unavailable. This package does not contain the generated `android/` scaffold yet.
