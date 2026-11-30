# Project status / handoff

**Current milestone:** v0.1.0  
**Status:** Upstream source is imported to `telegram-source-import`; the Android debug build workflow has been corrected, but no APK build has been verified yet.

## Completed
- [x] Created repository
- [x] Added project instructions, roadmap and handoff
- [x] Added manual source import workflow and imported upstream Telegram Android source to `telegram-source-import` (commit `11c6473`)
- [x] Confirmed the imported repository includes the Android source tree and recursive submodule configuration
- [x] Added and corrected the Android debug build workflow (SDK 36, Build Tools 36.0.0, CMake 3.22.1, NDK 27.2.12479018; explicit `afatDebug` task and APK artifact path)

## Next
1. Run **Android debug build** from GitHub Actions using the default `telegram-source-import` ref.
2. Inspect actual build logs and fix any dependency, native compilation, or configuration errors.
3. Verify the uploaded APK artifact.
4. Apply Blindgram branding and graphite theme once the imported baseline is verified.

## Notes
- User primarily works from Android/mobile.
- The import workflow writes to a separate `telegram-source-import` branch; it does not overwrite `main`.
- The build workflow can be manually dispatched from `main` and checks out the selected source ref. The explicit ref is needed because a push made with the repository's `GITHUB_TOKEN` does not automatically trigger another workflow.
- Build prerequisites are pinned to the values used by the imported Telegram Android source.
- Do not claim build/test success without actual CI evidence.
- Preserve upstream licensing and notices; identify the client as unofficial.
