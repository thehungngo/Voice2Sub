# Changelog

This changelog mirrors the public Voice2Sub release history from the official website and GitHub releases.

## v1.2.0 - TinyASR and Whisper, AI Recheck and more flexible Free usage

Date: 2027-01-01
Channel: stable

- Added TinyASR, a lightweight local speech recognition engine with downloadable language packs. Whisper remains available for subtitle generation, compatible GPU acceleration and English subtitle output.
- TinyASR can detect the spoken language automatically. If the required pack is missing or the language is uncertain, the app offers a download or manual language selection.
- Language packs are managed in one place for generation and editing, with up to three parallel downloads and individual progress, cancellation and resumption.
- AI Recheck lets you re-recognize the audio for an individual subtitle line in the editor, compare the suggested text with the original and apply it only when you choose.
- More flexible Free usage: 10 TinyASR files per 24-hour window, unlimited file count with Whisper Tiny/Base, and a shared allowance of three files with Whisper Small/Medium/Large. Free generation remains limited to 40 minutes per file; AI Recheck has a separate allowance of 10 per window.
- All five export formats (SRT, VTT, TXT, LRC and CSV) and optional audio enhancement or noise filtering are now available to Free and Pro users.
- Native system notifications let you know when subtitle generation finishes, with controls for notification types and sound.
- Improved subtitle timing for media with delayed audio or gaps in its timeline, helping exported captions and audio previews stay aligned with the original recording.

Direct-download users on 1.1.4 or 1.1.5 can now upgrade directly to 1.2.0 in the app. See [official downloads](https://voice2sub.pro.vn/download). At the time of this release, the Microsoft Store update was awaiting certification and publication.

## v1.1.5 — Desktop interface component update

**Date:** 2026-12-30

Changes from Voice2Sub 1.1.4:

### Changes

- Updated the app’s interface components.

In-app updates to this version require 1.1.4; use the [official manual installer](https://voice2sub.pro.vn/download) for older versions. Microsoft Store publication follows a separate schedule.

## v1.1.4 — Reliability, safer downloads and smoother upgrades

Date: 2026-07-25  
Channel: stable  
Status: current

Voice2Sub 1.1.4 improves startup reliability, media access, task cancellation, model and update downloads, subtitle export, and recovery of settings, history, and editing sessions across Windows, macOS, and Linux.

### Changes

- Improved startup and second-launch reliability across Windows, macOS, and Linux.
- Improved access to media stored in OneDrive, network locations, and folders with special characters, with clearer error messages.
- Safer cancellation and shutdown handling reduces leftover background processes and temporary files.
- Improved detection of missing, damaged, or incomplete models, with safer resumable model and update downloads.
- Safer subtitle export and data recovery help prevent accidental overwrites and preserve settings, history, and editor sessions.
- Improved upgrade compatibility from Voice2Sub 1.1.2 and 1.1.3. macOS now requires version 15.6 or later.

## v1.1.3 — Subtitle editor, timing review and safer edited export

Date: 2026-06-29  
Channel: stable  

Voice2Sub 1.1.3 adds a dedicated subtitle editor workflow for reviewing generated subtitles, opening supported subtitle files, adjusting text and timing, previewing audio, and exporting edited subtitle files safely.

### Changes

- Added a subtitle editor for reviewing generated subtitles and supported subtitle files.
- Added timing review and adjustment tools with audio preview.
- Added safer edited export workflow so reviewed subtitle files can be saved separately.
- Improved recent work and generated subtitle review flow.
- Improved subtitle editor multilingual UI polish across supported locales.
- Improved production website, download pages and multilingual release information for the editor release.

## v1.1.2 — English speech-to-subtitle translation and smoother multilingual experience

Date: 2026-06-05  
Channel: stable

Voice2Sub 1.1.2 adds optional English subtitle output, improves multilingual UI rendering, makes CUDA setup clearer, and updates the subtitle engine for better stability across Windows, Linux, and macOS.

### Changes

- Added English-only subtitle output.
- Added Original + English subtitle output mode.
- Improved multilingual rendering for Chinese, Japanese, Korean, Thai, and Hindi.
- Updated subtitle engine and media processing stability across Windows, Linux, and macOS.
- Improved CUDA setup and repair flow.

## v1.1.1 — Stability improvements for subtitle creation

Date: 2026-06-01  
Channel: stable

Voice2Sub 1.1.1 improves subtitle creation reliability, especially on macOS Apple Silicon, and handles long file names, Vietnamese accents, and special characters more smoothly.

### Changes

- Improved subtitle creation reliability on macOS Apple Silicon.
- Improved handling of long file names, Vietnamese accents, and special characters in file paths.
- Improved checks and recovery for local processing components.

## v1.1.0 — Batch subtitle creation and clearer progress tracking

Date: 2026-05-30  
Channel: stable

Voice2Sub 1.1.0 adds batch subtitle creation, clearer progress tracking, and more reliable file handling across Windows, macOS, and Linux.

### Changes

- Added batch subtitle creation for multiple audio or video files.
- Added clearer processing progress and status logging.
- Improved file selection, drag-and-drop, internal processing reliability, and update reliability.

## v1.0.5 — Linux support and smoother performance

Date: 2026-05-20  
Channel: stable

Voice2Sub 1.0.5 adds Linux availability and optimizes overall performance and stability.

### Changes

- Added Linux support.
- Improved overall performance and stability.

## v1.0.4 — Improved license management and safer updates

Date: 2026-05-18  
Channel: stable

Voice2Sub 1.0.4 improves license management reliability, activation experience, and update stability on Windows and macOS.

### Changes

- Improved license management reliability.
- Improved activation experience.
- Improved update reliability, safety, and stability.

## v1.0.3 — Runtime compatibility checks, clearer diagnostics and safer updates

Date: 2026-05-16  
Channel: stable

Voice2Sub 1.0.3 improves Windows runtime compatibility, diagnostics, and update safety.

### Changes

- Added checks for supported Microsoft Visual C++ Runtime on Windows.
- Added clearer native process logs, exit codes, and error messages.
- Improved update compatibility for older app versions.

## v1.0.2 — In-app CUDA setup, clearer download speed and free-duration limit

Date: 2026-05-13  
Channel: stable

Voice2Sub 1.0.2 updates CUDA setup on Windows, improves download progress feedback, and adds clearer free-version limits.

### Changes

- Added in-app CUDA setup flow on Windows.
- Improved download speed display for app updates, CUDA libraries, and AI model downloads.

## v1.0.1 — Audio Quality Enhancement speed and stop/cancel stability

Date: 2026-05-04  
Channel: stable

Voice2Sub 1.0.1 improves Audio Quality Enhancement speed and stop/cancel stability.

### Changes

- Optimized Audio Quality Enhancement processing speed.
- Improved stability when stopping or cancelling audio processing.

## v1.0.0 — Initial public release

Date: 2025-03-20  
Channel: stable

The first public release introduced the Voice2Sub desktop workflow for turning speech in video or audio into subtitles, transcripts, and editable text.

### Changes

- Added Windows x64 and macOS Apple Silicon builds.
- Added local speech recognition workflow.
- Added subtitle and plain-text output for creator, learning, and documentation workflows.
