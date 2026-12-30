# PSP2ANDROID
Android-first PSP ISO inspection and game-porting toolkit.

## v0.2 features
- Android Storage Access Framework ISO picker
- Basic ISO metadata and file-size inspection
- ISO 9660 Primary Volume Descriptor detection
- Read-only directory tree listing (bounded depth and entry count)
- No PSP executable code is run

## Build
Open this project in Android Studio with JDK 17 and Android SDK 35. Sync Gradle and run the `app` configuration.

## Important
This is not a universal ISO-to-APK converter. PSP executables use PSP-specific code and system APIs. A native Android port generally requires source code or a game-specific reimplementation/port, plus rights to use the game and its assets.

Only inspect games and assets you own or are authorized to use. Do not commit copyrighted ISOs, firmware, keys, or extracted game assets.
