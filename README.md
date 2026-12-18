# preview-releases

Signed and notarized downloads for jestacio-oss projects whose source code is not public yet.

- Releases are tagged `<project>-<component>-vYYYY.M.N` (e.g. `grapevine.photos-macos-v2026.12.0`).
- Each tag records the source commit and the SHA-256 of its assets; tags and releases are immutable.
- macOS apps are Developer ID-signed and notarized by Apple. Prefer installing via Homebrew:
  `brew install --cask jestacio-oss/tap/grapevine`

This repository contains no source code. Please report issues to the project maintainer directly.
