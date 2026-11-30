# Blindgram roadmap

**Vision:** Telegram, but your way.  
**Tagline:** DARK BY DESIGN.

## v0.1.0 — first working build
- [x] **P0** — Import upstream Telegram Android source and confirm repository structure/licensing baseline
- [x] **P0** — Create GitHub Actions source-import workflow
- [x] **P0** — Create and configure GitHub Actions debug build workflow (actual build still pending)
- [ ] **P1** — Produce and verify a debug APK through Actions
- [ ] **P1** — Apply Blindgram app name and basic branding
- [ ] **P1** — Implement the initial graphite dark palette
- [ ] **P1** — Preserve core login, chats, messaging and navigation
- [ ] **P2** — Document build steps, API credentials, and release/licensing requirements

## Future ideas (not part of v0.1.0)
- Connectivity diagnostics: investigate why native Telegram connectivity fails on certain networks and document lawful, safe troubleshooting; avoid building VPN/proxy infrastructure or circumvention features.
- Blind Themes: theme presets and customization
- Blind Control: settings hub for mod features
- Chat styling and personalization
- Privacy-oriented convenience settings
- Quick actions and gesture customization

## Design direction (tentative)
| Token | Value |
|---|---|
| Background | `#17181D` |
| Surface | `#22242C` |
| Elevated | `#343744` |
| Accent | `#8B83FF` |

Palette may change after the first build.
