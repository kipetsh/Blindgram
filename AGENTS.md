# AGENTS.md — Blindgram

## Purpose
Develop Blindgram, an unofficial Telegram Android client modification. The first milestone (v0.1.0) is a working client with basic Blindgram branding and a graphite dark theme, not a full redesign.

## Project workflow
- **Read `ROADMAP.md` and `STATUS.md` before starting work.**
- When the user says things like "check our plans", "look at the roadmap and do it", "continue", or "do the next task", use these files to identify the highest-priority feasible unfinished task and proceed without asking them to restate context.
- Update `STATUS.md` and `ROADMAP.md` after substantial progress; record blockers honestly.
- If the task is unclear, risky, requires user credentials, or involves an irreversible/release action, pause and ask.
- Make focused, reviewable commits. Do not mark work complete without verifying it.

## Technical and security rules
- Base the client on Telegram's official Android source, not a new messaging implementation.
- Verify upstream source, license and build instructions before importing or distributing it. Preserve all license files, notices and attribution.
- Clearly label Blindgram as an unofficial third-party client; do not imply affiliation with Telegram.
- Never commit API credentials, signing keys, passwords, private tokens, or other secrets. Use appropriate GitHub Actions secrets only when necessary.
- Do not claim code was compiled, tested, or an APK generated unless an actual result confirms it.
- Preserve upstream functionality; keep v0.1.0 scope limited to branding, theme and build setup.

## Build and verification
- Inspect available project instructions and source before changing files.
- Use available checks/build commands when the environment supports them.
- If direct execution is unavailable, state that limitation and rely on actual CI logs when available.
- Review workflow permissions and avoid unnecessary privileges.

## Scope
Prioritize the unfinished `v0.1.0` items in `ROADMAP.md`. Future feature ideas are not part of the initial milestone unless the user explicitly changes scope.
