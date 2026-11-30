# Project status / handoff

**Current milestone:** v0.1.0  
**Status:** Source-import automation added; upstream source has not yet been imported and no APK built.

## Completed
- [x] Created repository
- [x] Added project instructions, roadmap and handoff
- [x] Added manual source import workflow to create a separate `telegram-source-import` branch
- [x] Added debug APK build workflow

## Next
1. Run the **Import Telegram Android source** workflow from GitHub Actions.
2. Review the imported branch and its submodule initialization.
3. Check the **Android debug build** workflow result and fix build issues.
4. Apply Blindgram branding and graphite theme once the imported baseline is verified.

## Notes
- User primarily works from Android/mobile.
- The import workflow imports upstream recursively and pushes to a separate branch; it does not overwrite `main`.
- Telegram upstream currently documents Android Studio 2025.1.4, Android NDK 27.2.12479018 and Android SDK 36. Build prerequisites, API configuration and possible upstream workflow incompatibilities remain to be verified.
- Do not claim build/test success without actual CI evidence.
- Preserve upstream licensing and notices; identify the client as unofficial.
