# Project status / handoff

**Current milestone:** v0.1.0  
**Status:** Upstream source import succeeded to `telegram-source-import`; Android APK build is not yet verified.

## Completed
- [x] Successfully imported upstream Telegram Android source to `telegram-source-import` via Actions (commit `11c6473`)
- [x] Created repository
- [x] Added project instructions, roadmap and handoff
- [x] Added manual source import workflow to create a separate `telegram-source-import` branch
- [x] Added debug APK build workflow

## Next
1. Review the imported branch and submodule initialization.
2. Run/check the **Android debug build** workflow and fix build issues.
3. Apply Blindgram branding and graphite theme once the imported baseline is verified.
4. Investigate connection diagnostics for cases where Telegram requires VPN, with lawful/safe troubleshooting documented.

## Notes
- User primarily works from Android/mobile.
- The import workflow imports upstream recursively and pushes to a separate branch; it does not overwrite `main`.
- Telegram upstream currently documents Android Studio 2025.1.4, Android NDK 27.2.12479018 and Android SDK 36. Build prerequisites, API configuration and possible upstream workflow incompatibilities remain to be verified.
- Do not claim build/test success without actual CI evidence.
- Preserve upstream licensing and notices; identify the client as unofficial.
