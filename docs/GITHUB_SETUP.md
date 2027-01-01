# Maintaining Voice2Sub public product documentation

This repository is a public product and support repository, not the application source repository. Do not include proprietary program sources, backend code, credentials, customer data, build logs, or private QA artifacts.

## Repository information

- Description: Local-first AI subtitle generator and editor for Windows, macOS, and Linux.
- Website: https://voice2sub.pro.vn/
- Topics: subtitle-generation, speech-to-text, transcription, local AI, TinyASR, Whisper, platform and acceleration terms that reflect the actual app.

## Publishing a new public version

1. Verify the version, date, public installer links, platform requirements, changelog, and official update manifest against the live product website.
2. Update `README.md`, `README.vi.md`, and prepend the new release to `CHANGELOG.md`. Retain older release entries unchanged.
3. Create the version's GitHub Release with the existing `vX.Y.Z` tag convention and mark it latest once the direct-download release is public.
4. Link to [official downloads](https://voice2sub.pro.vn/download) and [release notes](https://voice2sub.pro.vn/whats-new). Do not duplicate the installers on GitHub; keep the verified website/CDN distribution as the source of truth.
5. Separate direct build availability from Microsoft Store certification/publication. Do not claim notarization or other signing status unless verified.
6. Verify the rendered README, changelog and GitHub latest release, including links. Do not move or delete historical release tags.

Keep `SUPPORT.md`, `SECURITY.md` and issue templates aligned with available support channels without exposing private user information.
