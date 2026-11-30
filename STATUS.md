# Project status / handoff

**Current milestone:** v0.1.0  
**Status:** The imported Telegram Android source successfully builds a debug APK through GitHub Actions. Blindgram branding and graphite theme are not yet applied.

## Completed
- [x] Created repository
- [x] Added project instructions, roadmap and handoff
- [x] Imported upstream Telegram Android source to `telegram-source-import` (commit `11c6473`)
- [x] Added Android debug workflow with SDK 36, Build Tools 36.0.0, CMake 3.22.1 and NDK 27.2.12479018
- [x] Optimized workflow with Android SDK and Gradle caching
- [x] **Verified successful debug APK build and artifact upload** (run `46333642917`, commit `3c541a7`)

## Build artifact
- Artifact name: `blindgram-debug-apk`
- CI run: https://github.com/kipetsh/Blindgram/actions/runs/46333642917
- Artifact archive size: approximately 124.6 MB
- Artifact expires: 2026-12-07

## Next
1. Apply Blindgram branding and app name.
2. Implement the initial graphite dark palette.
3. Build again and verify the themed APK.
4. Document build steps, API credentials and licensing/release requirements.

## Notes
- User primarily works from Android/mobile.
- The import workflow writes to a separate `telegram-source-import` branch; it does not overwrite `main`.
- Preserve upstream licensing and notices; identify the client as unofficial.
