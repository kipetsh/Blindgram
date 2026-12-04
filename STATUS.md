# Project status / handoff

**Current milestone:** v0.1.0  
**Status:** Telegram Android source is imported and the upstream debug build succeeds. The previous APK used Telegram's private-beta build flags, so it was not suitable as a normal-server Blindgram build. The corrected configuration is committed; its new CI build still needs to finish.

## Completed
- [x] Created repository and project documentation
- [x] Imported official Telegram Android source into `telegram-source-import`
- [x] Verified upstream source compilation through GitHub Actions (previous run: [47415238087](https://github.com/kipetsh/Blindgram/actions/runs/47415238087))
- [x] Identified private-beta flags in the debug build configuration
- [x] Disabled private-beta build flags in the regular debug variant
- [x] Changed the visible application name to Blindgram
- [x] Added CI checks for the normal-backend flags and resulting APK package/name

## Important installation note
Telegram's test-backend selection is persisted in the app's local `tgnet.dat` configuration. Before signing in with a normal Telegram account, clear Blindgram's app storage once (Android Settings → Apps → Blindgram → Storage → Clear data). This removes the old test-session data and restores the default production backend. It does not delete the user's Telegram account or cloud chats.

## Pending verification
- [ ] Confirm the corrected APK build succeeds in Actions
- [ ] Install the APK and verify the login flow against the normal Telegram backend
- [ ] Apply and verify the graphite dark theme
- [ ] Review app identity, signing and Firebase/push configuration before a stable release

## Notes
- The current deliverable remains a debug-signed APK, not a Play Store production release.
- The debug package keeps Telegram's existing beta application ID so its Firebase configuration remains compatible and it can coexist with the stable Telegram app.
- Preserve upstream license notices and identify Blindgram as an unofficial third-party client.
- Never claim account login is verified until a real device test confirms it.
