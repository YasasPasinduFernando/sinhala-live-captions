# Contributing to Sinhala Live Captions

Thank you for your interest in improving **Sinhala Live Captions (සිංහල සජීවී උපසිරැසි)**. This project exists to make everyday spoken Sinhala conversations more accessible for Deaf and hard-of-hearing people using freely available technologies.

## Ways to Contribute

- **Test on real Android devices**: Test Sinhala (`si-LK`) device recognition and offline Whisper (`tiny` / `base`) on different Android versions, OEMs, and Google Speech Services versions using [docs/TEST_PLAN.md](docs/TEST_PLAN.md).
- **Accessibility improvements**: Improve readability, TalkBack semantics, high-contrast colors, font scaling, and low-vision / Deaf-first ergonomics.
- **Sinhala UI copy & localization**: Review and refine Sinhala phrasing in [lib/core/app_strings.dart](lib/core/app_strings.dart) so messages remain clear, respectful, and unambiguous.
- **Bug fixes & speech pipeline improvements**: Improve recognition restart reliability, audio buffering, or offline model handling.
- **iOS & Web expansion**: Explore iOS `SFSpeechRecognizer` / Core ML Whisper support or companion web accessibility improvements.

## Local Development Setup

### Prerequisites

- **Flutter SDK**: 3.47.1 (stable) or compatible
- **Dart SDK**: 3.13.1+
- **Java**: JDK 17
- **Android SDK**: `minSdk` 24 (Android 7.0+), Android SDK 36 (`compileSdk` configured by Flutter)

### Setup & Verification

```bash
git clone https://github.com/YasasPasinduFernando/sinhala-live-captions.git
cd sinhala-live-captions
flutter pub get
flutter analyze
flutter test
```

If you are building a release APK locally, follow the signing configuration notes in [README.md](README.md#building-from-source) and never commit `key.properties`, `.jks`, or `.keystore` files.

## Coding & Verification Standards

1. **Preserve accessibility**: Keep interactive touch targets large (minimum 56–72 dp where established), keep Sinhala captions prominent, and ensure light, dark, and high-contrast themes remain legible.
2. **Protect user privacy**: Never log raw audio, transcripts, or personal data, and never trigger microphone capture automatically on app launch.
3. **Keep facts honest**: Automated tests in `test/` use fakes and do not measure real Sinhala Word Error Rate (WER) or latency. When reporting device test results, record only observed outputs following [docs/TEST_PLAN.md](docs/TEST_PLAN.md) and [docs/ASR_EVALUATION.md](docs/ASR_EVALUATION.md).
4. **Keep changes focused**: Run `flutter analyze` and `flutter test` before opening a Pull Request, and include tests for any controller, engine, or UI state changes.

## Pull Request Process

1. Fork the repository and create a descriptive branch (e.g., `fix/device-restart-delay` or `docs/samsung-test-results`).
2. Keep commits small and meaningful.
3. Complete the checklist in the Pull Request template, noting whether checks ran on real Android hardware or via automated unit/widget tests.
