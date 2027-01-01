# Voice2Sub - Local AI Subtitle Generator & Subtitle Editor

**Turn video and audio into subtitles and transcripts, then refine them on your own computer.** Voice2Sub is a desktop app for Windows, macOS and Linux with two local recognition engines, batch processing and a complete subtitle review workflow. Your media stays on your device during recognition and editing.

[Download Voice2Sub](https://voice2sub.pro.vn/download) · [Features](https://voice2sub.pro.vn/features) · [What's new](https://voice2sub.pro.vn/whats-new) · [Tiếng Việt](README.vi.md)

## Latest release: v1.2.0

Choose TinyASR or Whisper for subtitle generation, re-recognize individual subtitle lines in the editor, and manage downloadable language packs. Free users now have more flexible usage and access to all five export formats and optional audio filters.

[Release notes](https://github.com/thehungngo/Voice2Sub/releases/latest) · [Changelog](CHANGELOG.md)

## Two local speech recognition engines

| Engine | What it offers |
| --- | --- |
| **TinyASR** | Lightweight CPU-based transcription, 94 selectable language, script and dialect options using 38 shared language packs, automatic spoken-language detection or manual selection. One selected language per recognition session. |
| **Whisper** | Local Whisper models from Tiny to Large, model selection, optional English subtitle translation with compatible models, and GPU acceleration on supported hardware. |

Both engines generate subtitles from local media. Choose the engine and model that fit your file, language and hardware. Download the required models or packs when needed; the actual speech recognition runs locally.

[Learn about TinyASR transcription](https://voice2sub.pro.vn/tinyasr-transcription) · [AI Recheck guide](https://voice2sub.pro.vn/ai-subtitle-recheck).

## Create and edit subtitles in one workflow

- **Batch generation:** process multiple media files and follow their progress, with generation history for reopening results.
- **Whisper English subtitles:** generate source-language subtitles, English subtitles, or separate Original + English files with a compatible Whisper model.
- **Subtitle editor:** import SRT files or open generated subtitles, preview audio and waveform, adjust text and timing, split or merge lines, use Find/Replace and Undo/Redo, and resume saved drafts.
- **AI Recheck:** re-recognize the audio of an individual subtitle line with TinyASR, compare the suggested text against the existing line, and decide whether to apply it.
- **Export:** SRT, VTT, TXT, LRC and CSV in both Free and Pro. Optional audio enhancement and noise filtering are also available in Free and Pro.
- **Notifications:** configurable system notifications for completed jobs, subject to system permissions and desktop support.
- **Multilingual interface:** English, Vietnamese, Simplified Chinese, Japanese, Korean, Russian, French, German, Hindi and Thai.

## Free and Pro

Free users can process files of up to 40 minutes. TinyASR allows ten successful files per 24-hour usage window; Whisper Tiny and Base have no file-count cap, while Small, Medium and Large share three successful files per window. AI Recheck has a separate ten-use allowance per 24-hour window.

Valid Pro licenses remove these duration and usage limits. New Pro purchases are currently unavailable; existing licenses remain valid under their terms. See the [official Pro information](https://voice2sub.pro.vn/upgrade).

## Download & system requirements

| Platform | Available build | Requirements |
| --- | --- | --- |
| Windows | [x64 MSI installer](https://voice2sub.pro.vn/download) | Windows 10 or Windows 11, 64-bit |
| macOS | [Universal DMG](https://voice2sub.pro.vn/download) | macOS 15.6+, Apple Silicon or Intel |
| Linux | [x64 .deb / portable .tar.gz](https://voice2sub.pro.vn/download/linux) | glibc 2.35+ and compatible system libraries, e.g. Ubuntu 22.04+ |

Whisper can use CUDA on supported NVIDIA GPUs on Windows/Linux and Metal on supported Apple Silicon Macs; CPU processing remains available. TinyASR runs locally on CPU. The macOS build is not Apple-notarized; follow the installation guide included in the DMG.

**Upgrading:** direct-download users on Voice2Sub 1.1.4 or 1.1.5 can now update directly to 1.2.0 through the app. If you use an older version, use the official manual installer. The 1.2.0 update for [Microsoft Store](https://apps.microsoft.com/detail/9NW09XDK5420) was submitted on January 1, 2027 and is awaiting certification and publication.

## Local processing and privacy

Voice2Sub processes speech recognition and subtitle editing on your device, without uploading source media or transcripts to an online recognition service. First-time model and language-pack downloads, app updates and online license services may require an internet connection. See the [privacy policy](https://voice2sub.pro.vn/privacy).

## Support and release history

- [Report a bug or request a feature](https://github.com/thehungngo/Voice2Sub/issues)
- [Support guidelines](SUPPORT.md) · [Security policy](SECURITY.md)
- [GitHub Releases](https://github.com/thehungngo/Voice2Sub/releases) · [Full changelog](CHANGELOG.md) · [Website release notes](https://voice2sub.pro.vn/whats-new)

Voice2Sub is proprietary commercial software. This public repository contains product documentation, release notes and issue tracking, not the application's source code. All rights reserved.
