# Changelog

All notable changes to **Sinhala Live Captions (සිංහල සජීවී උපසිරැසි)** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Redesigned project `README.md` with architecture diagram, online vs. offline comparison, installation guide, and verified technical documentation.
- Community and open-source governance documentation (`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, GitHub issue/PR templates).
- GitHub Actions CI workflow (`.github/workflows/flutter-ci.yml`) for static analysis, unit/widget tests, and Android build validation.

## [1.0.0+1] - 2026-10-14

### Added
- Initial Android application (`com.sinhalacaptions.sinhala_live_captions`, Android minSdk 24 / Android 7.0+).
- Native Android `SpeechRecognizer` integration (`LiveSinhalaRecognizer.kt`) and `RecognizerIntent` voice-typing fallback targeting Sinhala (`si-LK`) without substituting English.
- Offline speech recognition via `whisper_cpp_flutter_plus` (`0.5.1`) supporting multilingual `tiny` (~74.1 MB) and `base` (~141.1 MB) models with SHA-256 verification and resumable downloads.
- Live network connectivity monitoring via Android `ConnectivityManager` (`NetworkMonitor.kt`).
- Large, Sinhala-first live caption UI (`24–72` font size range, default `48`), light and dark themes, and high-contrast mode persisted with `shared_preferences` (`2.5.6`).
- Automated test suite covering session lifecycle, locale selection, device engine error/restart handling, Whisper snapshot diffing/model management, settings persistence, and widget ergonomics.
