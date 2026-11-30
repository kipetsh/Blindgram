# Blindgram development instructions

## Project goal
Blindgram is an unofficial Telegram Android client modification. The first milestone (v0.1.0) is limited to recognizable Blindgram branding and a custom dark theme while retaining core Telegram functionality.

## Requirements
- Base the client on the official Telegram Android source, not a new messaging implementation.
- Keep upstream licensing and notices intact (Telegram's source is GPL-2.0; verify the exact upstream license files before distribution).
- Clearly identify the app as an unofficial third-party client.
- Do not embed API credentials, signing keys, passwords, or other secrets in committed source.
- Never claim an APK was built or tested unless an actual build/test result confirms it.
- Prefer small, reviewable commits and preserve upstream functionality.
- First milestone: branding and dark theme only; defer redesign and extra features.
