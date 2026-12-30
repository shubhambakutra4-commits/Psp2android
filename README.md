# PSP2ANDROID

**An Android-first PSP ISO inspection and game-porting workspace.**

PSP2ANDROID is an open-source *tooling project*, not a one-click universal ISO-to-APK converter. PSP games contain platform-specific executable code and system calls; extracting an ISO does not make that code run natively on Android.

## Current starter features
- Android document picker for user-selected `.iso` files
- Basic ISO file metadata and header inspection
- Clear separation between ISO inspection and future porting workflows
- No game files are bundled in this repository

## Planned roadmap
1. ISO validation and metadata inspection
2. Read-only ISO 9660/UDF directory listing
3. PSP asset inventory (textures, audio, models, archives)
4. Manual porting workspace and exportable reports
5. Android-native runtime modules for games whose source/code can legally and technically be ported
6. Per-game testing and APK packaging

## Build
- Android Studio (current stable)
- JDK 17
- Android SDK 35

Open this folder in Android Studio and let Gradle sync. Run the `app` configuration on an Android device or emulator.

## Important limitations
A generic PSP ISO cannot normally be converted directly into a native Android APK. A real port may require source code, engine-specific tools, replacement of PSP APIs, input/audio/graphics work, and extensive testing. This app intentionally does not execute PSP binaries.

## Legal
Only inspect or port games and assets you own or are authorized to use. Do not upload copyrighted game ISOs, keys, firmware, or extracted assets to this repository. Follow each game's license and applicable law.

## Contributing
Issues and pull requests are welcome. Start with ISO validation and read-only filesystem inspection before attempting game-specific porting.
