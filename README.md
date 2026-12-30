# Voice2Sub — Local AI Subtitle Generator & Subtitle Editor

**Create subtitles, transcribe speech and edit timing on your own computer.** Voice2Sub combines local Whisper-based speech recognition, a practical subtitle editor and batch processing in a cross-platform desktop app for creators, educators, editors and anyone working with recorded speech.

[Download Voice2Sub](https://voice2sub.pro.vn/download) · [Features](https://voice2sub.pro.vn/features) · [What's new](https://voice2sub.pro.vn/whats-new) · [Tiếng Việt](README.vi.md)

## Latest release: v1.1.5

Released December 30, 2026. This maintenance update refreshes the desktop interface libraries and bundled .NET 10 runtime, and improves how optional installation statistics distinguish a first installation from an app upgrade. Your usual subtitle generation, editing and export workflow stays the same.

[Release notes](https://github.com/thehungngo/Voice2Sub/releases/latest) · [Changelog](CHANGELOG.md)

## Create and edit subtitles in one workflow

- **Local AI transcription:** generate subtitles and transcripts from video or audio files without uploading your source media to a transcription service. Select from up to 99 recognition languages.
- **Batch processing:** process multiple selected files in a single run, with clear progress and result history.
- **English subtitle output:** choose subtitles in the source language, English only, or separate original + English files where supported.
- **Subtitle editor:** import existing subtitle files or open generated results; preview audio, adjust cue timing and text, split or merge lines, use Find/Replace and Undo/Redo, save drafts and export edited files separately.
- **Flexible exports:** SRT, VTT, TXT, LRC, CSV and JSON for editors, video platforms, notes and further processing.
- **Hardware acceleration:** CUDA on supported NVIDIA GPUs in Windows/Linux, Metal on supported Apple Silicon Macs, with CPU processing where GPU acceleration is unavailable.

## Download & system requirements

| Platform | Available build | Requirements |
| --- | --- | --- |
| Windows | [x64 MSI installer](https://voice2sub.pro.vn/download) | Windows 10 or Windows 11, 64-bit |
| macOS | [Universal DMG](https://voice2sub.pro.vn/download) | macOS 15.6+, Apple Silicon or Intel |
| Linux | [x64 .deb / portable .tar.gz](https://voice2sub.pro.vn/download/linux) | glibc 2.35+ and compatible system libraries, e.g. Ubuntu 22.04+ |

Voice2Sub is free to download; some functionality is subject to license terms. The macOS build is not Apple-notarized; use its included installation guide. [Microsoft Store](https://apps.microsoft.com/detail/9NW09XDK5420) is a separate Windows distribution channel whose update can arrive later than the direct downloads.

For 1.1.5, the in-app update path requires 1.1.4. Use the official manual installer if upgrading from an older version.

## Local processing and privacy

Speech recognition and subtitle editing process local media on your computer. First-time component/model downloads, updates and online license services may require a connection. Optional installation statistics are enabled by default; to disable them, set `VOICE2SUB_DISABLE_TELEMETRY=1` before starting the app. See the [privacy policy](https://voice2sub.pro.vn/privacy) for the details.

## Support and release history

- [Report a bug or request a feature](https://github.com/thehungngo/Voice2Sub/issues)
- [Support guidelines](SUPPORT.md) · [Security policy](SECURITY.md)
- [GitHub Releases](https://github.com/thehungngo/Voice2Sub/releases) · [Full changelog](CHANGELOG.md) · [Website release notes](https://voice2sub.pro.vn/whats-new)

Voice2Sub is proprietary commercial software. This public repository contains product documentation, release notes and issue tracking, not the application's source code. All rights reserved.
