# filen-cli-armv7 — project instructions

The README is the spec: what the workflow builds, the patch it applies, and its status.

## Global rules
The user's global workflow is canonical in koedx/dotfiles `docs/workflow/` and applies here. Claude's memory holds a condensed copy: `/preferences.md`, plus `/rules/apps.md` before app work. If that memory isn't visible in this session, read `docs/workflow/` from the dotfiles repo before starting. This file holds only filen-cli-armv7's own rules; never restate global ones here.
- Candidates for the global rules or reference files (a new preference, glossary, wordlist or proper-name entry): when the user agrees, attach koedx/dotfiles and commit one fragment, `docs/inbox/filen-cli-armv7-<UTC timestamp>.md`, to `main` (format in `docs/inbox/README.md`), editing nothing else.

## filen-cli-armv7
- This repo holds only the build workflow; upstream (`FilenCloudDienste/filen-rs`) is AGPL-3.0 and is never vendored here.
- Builds run only in GitHub Actions (cross-compiling for `armv7-linux-androideabi`, to run in Termux on the tablet).
- The workflow's TLS patch (dropping `"android"` from `PLATFORM_NET_TARGET_OSES`, so rustls' bundled roots are used) stays a documented, reproducible patch, published with each release as `tls-patch.diff`.
- Status stays UNVERIFIED in the README until a build has been tested on the tablet.
