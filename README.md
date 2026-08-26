# Mem-matchy — releases

Built, signed and notarized downloads for **Mem-matchy**, a flashcard app for
macOS.

This repository holds no source code. It exists so the app can fetch its update
manifest anonymously — the source repository is private, and GitHub requires
authentication to download release assets from a private repository, which an
installed app cannot provide.

## Install

Grab the latest `.dmg` from [Releases](../../releases/latest), open it, and drag
the app to Applications. Every build is signed with a Developer ID certificate
and notarized by Apple, so it opens without a Gatekeeper warning.

Apple Silicon only for now.

## Updating

The app checks for updates on launch and can install them from
**Mem-matchy → Check for Updates…**. Updates are verified against a signing key
before anything is installed, so hosting these files is not the same as being
able to push code.
