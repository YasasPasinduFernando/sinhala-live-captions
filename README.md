<div align="center">

<img src="assets/icon/app_icon.png" alt="Sinhala Live Captions App Icon" width="128" height="128" />

# Sinhala Live Captions

### සිංහල සජීවී උපසිරැසි

**Making everyday conversations more accessible, one Sinhala caption at a time.**

![Flutter](https://img.shields.io/badge/Flutter-3.47.1-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.13.1-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024%2B)-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0.0%2B1-informational)
![Locale](https://img.shields.io/badge/Sinhala-si--LK%20%7C%20si-blue)
![Offline AI](https://img.shields.io/badge/Offline%20STT-whisper.cpp-purple)

[Download APK (Releases)](https://github.com/YasasPasinduFernando/sinhala-live-captions/releases) · [Architecture](docs/ARCHITECTURE.md) · [Test Plan](docs/TEST_PLAN.md) · [Security & Privacy](SECURITY.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## Why This Project Exists

**Sinhala Live Captions** began with a personal request from a senior colleague whose father was experiencing hearing loss. He asked if it would be possible to build a straightforward mobile app that turns spoken Sinhala into readable text in real time so everyday conversations at home could remain accessible.

The initial working prototype was built in one sleepless night using freely available speech-to-text tooling, Flutter, and native Android speech APIs—with no paid cloud transcription APIs, no user accounts, and no backend infrastructure. After positive feedback from its first user, this project is being shared openly so Deaf and hard-of-hearing Sinhala speakers, families, and open-source contributors can use, test, and improve it together.

---

## Key Features

- **Sinhala-First Accessibility UI**: Large, high-legibility controls and Sinhala labels (`සිංහල සජීවී උපසිරැසි`), with the most recent confirmed caption displayed at full size and older lines scaled above it for context.
- **Adjustable Typography**: Caption font size customizable from `24` to `72` (default `48`), with automatic scroll-to-latest and a **Jump to latest** (`නවතම පෙළ`) button when scrolling back.
- **Light, Dark, and High-Contrast Themes**: Pure black/white surfaces and strong borders in high-contrast mode for low-vision and bright/dim environments.
- **Two Speech Recognition Engines**:
  - **Device Recognition (`si-LK`)**: Uses Android's native `SpeechRecognizer` via Google's installed speech service (`LiveSinhalaRecognizer.kt`) for live partial and final Sinhala captions, with a one-shot `RecognizerIntent` voice-typing fallback when needed. English is never substituted for Sinhala.
  - **Offline Whisper (`whisper.cpp`)**: Runs locally on-device via `whisper_cpp_flutter_plus` (`0.5.1`) using Whisper `tiny` or `base` multilingual models with `language: 'si'` forced (auto-detection and translation disabled).
- **Zero-Cost, Account-Free Architecture**: No Google Cloud Speech-to-Text billing, no API keys, no developer-operated servers, and no user sign-in required.
- **Privacy-Aware Microphone & Data Controls**: Microphone capture never starts automatically on app launch, stops when leaving the screen or backgrounding the app, and neither audio nor transcripts are written to disk.

---

## Showcase & Screenshots

<div align="center">

| Overview & Modes | Live Sinhala Captions | Offline Whisper AI |
| :---: | :---: | :---: |
| <img src="docs/showcase/01-Sinhala-Live-Captions-Cover.png" alt="Sinhala Live Captions overview showcasing Recognition modes, Live Sinhala captions, and Offline Whisper screens" width="280" /> | <img src="docs/showcase/02-Live-Sinhala-Transcription.png" alt="Live Sinhala Captions screen showing large readable Sinhala transcription text" width="280" /> | <img src="docs/showcase/03-Offline-Whisper-AI.png" alt="Settings screen showing Device mode and Offline Whisper tiny (74.1 MB) and base (141.1 MB) models" width="280" /> |

</div>

> Showcase graphics built from authentic application screenshots and the official app icon. They illustrate the interface and modes only and do not constitute formal physical-device benchmark verification of the `v1.0.0` release APK.

---

## Online vs. Offline Speech Recognition

Sinhala Live Captions intentionally separates its two speech modes rather than pretending they behave identically:

| Feature | Device Recognition (`උපාංග හඳුනාගැනීම`) | Offline Whisper (`නොබැඳි Whisper`) |
| --- | --- | --- |
| **Engine** | Android `SpeechRecognizer` (`LiveSinhalaRecognizer.kt`) + `RecognizerIntent` fallback | Local `whisper.cpp` via `whisper_cpp_flutter_plus` (`0.5.1`) |
| **Locale / Language** | Direct `si-LK` request (prefers Google `RecognitionService`) | Forced `language: 'si'`, `detectLanguage: false`, `translate: false` |
| **Internet Required?** | **Yes** — typically requires internet for Google speech recognition | **No** after model download (internet needed only to download model) |
| **Audio Leaves Device?** | **Yes** — processed by the phone's installed speech service (e.g., Google) | **No** — 16 kHz mono PCM chunks stay strictly on-device |
| **Cost / API Key** | Free on supported Android devices (not paid Google Cloud STT API) | Free, open-weight Whisper models from Hugging Face |
| **Live Partial Captions** | Yes (replaced live until final result arrives) | Yes (streaming `partialText` + cumulative `confirmedText`) |
| **Continuous Behavior** | Session-based; auto-restarts after silence up to 5 consecutive failures | Continuous 100 ms chunk streaming while active (`WhisperPerformanceMode.responsive`) |

---

## Offline Whisper Model Comparison

Only **multilingual** models are offered (`tiny.en` and `base.en` are excluded). Models are never downloaded automatically—you trigger downloads manually in **Settings** (`සැකසුම්`), and files are verified against pinned Hugging Face LFS SHA-256 checksums before use. Partial downloads (`.part`) support resuming when interrupted.

| Model ID | File Name | Download Size | Exact Size | SHA-256 Verification | Notes |
| --- | --- | --- | --- | --- | --- |
| `tiny` | `ggml-tiny.bin` | **~74.1 MB** | `77,691,713` bytes | `be07e048...1b21` | Smaller download, faster load; short silent windows can still hallucinate without strong speech |
| `base` | `ggml-base.bin` | **~141.1 MB** | `147,951,465` bytes | `60ed5bc3...2efe` | Larger multilingual model; heavier CPU/RAM demand on entry-level phones |

> **Honest accuracy note**: Checksum verification confirms file integrity, not Sinhala Word Error Rate (WER). Neither `tiny` nor `base` Sinhala recognition accuracy has been formally benchmarked on-device yet. See [docs/ASR_EVALUATION.md](docs/ASR_EVALUATION.md).

---

## Installation (For Android Users)

1. Open the [GitHub Releases page](https://github.com/YasasPasinduFernando/sinhala-live-captions/releases).
2. Download the latest APK asset (e.g., `sinhala-live-captions-v1.0.0.apk`).
3. On your Android phone (**Android 7.0 / API 24 or newer**), open the downloaded `.apk` file and allow installation from your browser or file manager if prompted.
4. Open **සිංහල උපසිරැසි** (**Sinhala Live Captions**).
5. Choose **Device Recognition** (requires internet & Google speech services) or **Offline Whisper** (open **Settings** first to download `tiny` or `base`).
6. Tap **Start Captions** (`උපසිරැසි අරඹන්න`), then tap **Start** (`ආරම්භය`) and grant microphone permission when prompted.

---

## Architecture Overview

Flutter UI and speech orchestration are decoupled behind the `SpeechEngine` contract and `CaptionSessionController` (`ChangeNotifier`). Production `main.dart` wires native Android platform channels for `SpeechRecognizer`, `RecognizerIntent`, and `ConnectivityManager`, alongside `PluginWhisperRuntime` and `CatalogWhisperModelStore`.

```mermaid
flowchart TB
    UI["Flutter Accessibility UI<br/>(HomeScreen · LiveCaptionsScreen · SettingsScreen)"]
    Ctrl["CaptionSessionController<br/>(Serialized Lifecycle · Append-Only Confirmed · Replace Provisional)"]
    Settings["AppSettingsController<br/>(shared_preferences: Font 24-72, Theme, Contrast, Mode, Model)"]

    subgraph DevicePath["Online Device Path (si-LK)"]
        DSE["DeviceSpeechEngine"]
        ALSC["AndroidLiveSpeechClient<br/>& PlatformVoiceTypingClient"]
        KT["MainActivity.kt<br/>LiveSinhalaRecognizer.kt"]
        GSR["Android SpeechRecognizer /<br/>Google Speech Service (si-LK)"]
    end

    subgraph OfflinePath["Offline Whisper Path (si)"]
        WSE["WhisperSpeechEngine"]
        PWR["PluginWhisperRuntime<br/>& CatalogWhisperModelStore"]
        WCPP["whisper_cpp_flutter_plus 0.5.1<br/>(16 kHz Mono PCM -> whisper.cpp)"]
        Models["ggml-tiny.bin / ggml-base.bin<br/>(SHA-256 Verified Local Storage)"]
    end

    Net["NetworkStatus <-> NetworkMonitor.kt<br/>(Android ConnectivityManager)"]

    UI --> Ctrl
    UI --> Settings
    UI --> Net
    Ctrl --> DSE
    Ctrl --> WSE
    DSE --> ALSC --> KT --> GSR
    WSE --> PWR --> WCPP --> Models
```

### Project Directory Structure

```text
sinhala-live-captions/
├── android/app/src/main/
│   ├── AndroidManifest.xml                   # RECORD_AUDIO, INTERNET, ACCESS_NETWORK_STATE, queries
│   ├── build.gradle.kts                      # App ID, minSdk 24, Java/Kotlin 17, signing config
│   └── kotlin/com/sinhalacaptions/sinhala_live_captions/
│       ├── MainActivity.kt                   # MethodChannel & EventChannel host
│       ├── LiveSinhalaRecognizer.kt          # Direct si-LK Android SpeechRecognizer wrapper
│       └── NetworkMonitor.kt                 # ConnectivityManager live internet status
├── assets/icon/                              # Authentic app_icon.png & adaptive foreground
├── docs/
│   ├── ARCHITECTURE.md                       # Detailed speech contract & lifecycle rules
│   ├── ASR_EVALUATION.md                     # Whisper streaming parameters & inspection notes
│   ├── PHASE_STATUS.md                       # Implementation status & pending device checks
│   ├── PRODUCT_BRIEF.md                      # Scope & non-goals
│   ├── ROADMAP.md                            # Completed milestones & next steps
│   ├── TEST_PLAN.md                          # Automated coverage & physical phone checklist
│   └── showcase/                             # Authentic showcase graphics for README
├── lib/
│   ├── main.dart                             # Production dependency wiring
│   ├── app/                                  # MaterialApp, lifecycle stop-on-background, themes
│   ├── core/                                 # AppStrings (Sinhala/English), RecognitionMode, SessionPhase
│   ├── features/
│   │   ├── home/                             # Mode selection, network indicator, model status
│   │   ├── captions/                         # LiveCaptionsScreen & CaptionView
│   │   └── settings/                         # Font slider (24-72), theme, contrast, model download
│   └── services/
│       ├── network/                          # NetworkStatus channel client
│       └── speech/                           # CaptionSessionController, engines, Whisper & Android adapters
├── test/                                     # Unit & widget tests using deterministic fakes
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
└── pubspec.yaml
```

---

## Developer Setup & Building from Source

### Prerequisites

- **Flutter**: `3.47.1` (stable)
- **Dart**: `3.13.1` (`sdk: ^3.13.1`)
- **Java**: JDK 17
- **Android SDK**: `minSdk` 24, `compileSdk` / `targetSdk` managed by Flutter (tested with Android SDK 36 & Gradle 9.3.1)

### Run Checks & Tests

```bash
git clone https://github.com/YasasPasinduFernando/sinhala-live-captions.git
cd sinhala-live-captions
flutter pub get
flutter analyze
flutter test
```

### Build APKs

```bash
# Debug APK
flutter build apk --debug

# Release APK (universal)
flutter build apk --release

# Release APKs split by ABI (smaller per-architecture downloads)
flutter build apk --release --split-per-abi
```

Output path for universal release APK: `build/app/outputs/flutter-apk/app-release.apk`.

#### Release Signing

`android/app/build.gradle.kts` reads signing credentials from a gitignored `android/key.properties` file (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`) or from environment variables (`ANDROID_KEYSTORE_PATH`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`). When neither is configured, release builds produce an unsigned APK instead of falling back to the debug key.

---

## Technical Implementation Details

- **Direct `si-LK` Android Integration**: `speech_to_text` only exposes locales returned by the platform query, which on some Android devices omits `si` even when Google Voice Typing supports `si-LK`. `LiveSinhalaRecognizer.kt` resolves Google's `RecognitionService` directly (`com.google.android.googlequicksearchbox` or a Google speech package), sends `RecognizerIntent.EXTRA_LANGUAGE = "si-LK"` with `EXTRA_PARTIAL_RESULTS = true`, and falls back once to `RecognizerIntent.ACTION_RECOGNIZE_SPEECH` if live recognition rejects the locale or fails to start. `SpeechToTextDeviceClient` remains available in `lib/services/speech/`.
- **Whisper Streaming Configuration**: `PluginWhisperRuntime` captures 16 kHz mono PCM in 100 ms chunks via `WhisperRecorder`, enforces `language: 'si'`, `detectLanguage: false`, `translate: false`, `suppressNonSpeechTokens: true`, and `logProbabilityThreshold: -0.8` with `WhisperPerformanceMode.responsive`. `ConfirmedSnapshot` diffs cumulative confirmed snapshots so only new text segments are appended.
- **Session Serialization & Lifecycle Safety**: `CaptionSessionController` serializes `start`, `stop`, `cancel`, and `selectMode` calls, prevents duplicate consecutive confirmed segments, ignores late events after user `stop()`, and automatically stops active sessions when the user navigates back or backgrounds the app (`WidgetsBindingObserver`).

---

## Privacy & Permissions

| Permission | Why It Is Requested | When It Is Used |
| --- | --- | --- |
| `RECORD_AUDIO` | Capture spoken Sinhala for live captioning | Requested only when you tap **Start** (`ආරම්භය`), never at app launch |
| `INTERNET` | Online Android speech recognition & manual Whisper model downloads | Used during Device mode and when downloading models in Settings |
| `ACCESS_NETWORK_STATE` | Show whether the phone currently has internet access | Read by `NetworkMonitor.kt` for the status indicator |

- **No storage of audio or captions**: Transcripts exist only in RAM during your session and are erased on **Clear** or app exit.
- **Local preferences only**: `shared_preferences` saves `caption_font_size`, `theme_preference`, `high_contrast`, `recognition_mode`, and `whisper_model_id`.
- See [SECURITY.md](SECURITY.md) for full details.

---

## Known Limitations

- **Unmeasured Sinhala Accuracy on Physical Hardware**: Automated tests use deterministic fakes (`62` passing tests) and do not measure real-world Sinhala WER, latency, or battery usage.
- **Device Recognition Continuity**: Android's `SpeechRecognizer` can stop after silence (`2.5 s` complete silence / `2.0 s` possibly complete silence). The app attempts automatic restarts up to `5` consecutive failures, which is not guaranteed uninterrupted captioning.
- **Whisper `tiny` Hallucinations on Silence**: `whisper_cpp_flutter_plus` streaming forces `no_context` on; short or quiet windows on `tiny` can still produce off-language text. Testing `base` in quiet conditions is recommended when evaluating offline accuracy.
- **Android Only (Currently)**: Native Kotlin channels target Android 7.0+ (API 24+). iOS and Web are not implemented in this repository.
- **Font Size Migration Note**: In `AppSettingsController.load()`, previously saved font sizes below `40` are reset to the default `48` on app restart (intended as a one-time upgrade from the earlier `30` default); within a running session, the slider supports `24–72`.

---

## Troubleshooting

- **"Speech service did not start" / missing Sinhala in Device mode**: Ensure Google Speech Services / the Google app is installed and updated, internet is connected, and microphone permission is enabled in **Android Settings > Apps > Sinhala Live Captions > Permissions**.
- **Offline Whisper button cannot start**: Open **Settings** (`සැකසුම්`) and download `tiny` (~74.1 MB) or `base` (~141.1 MB) first; the model must reach the SHA-256 verified ready state.
- **Model download interrupted or invalid**: Use **Retry download** (`නැවත උත්සාහ කරන්න`) or **Remove model** (`ආකෘතිය ඉවත් කරන්න`) in Settings while no caption session is active.

---

## Roadmap & Future Opportunities

- **Physical Device Benchmarks**: Complete the [docs/TEST_PLAN.md](docs/TEST_PLAN.md) checklist across mid-range and budget Android devices for both `si-LK` and offline Whisper `tiny`/`base`.
- **iOS Support**: Implement a Swift `SpeechEngine` adapter using Apple's `SFSpeechRecognizer` (`si-LK` availability check) and `whisper_cpp_flutter_plus` Core ML / Metal acceleration on iOS.
- **Web Accessibility Companion**: Build or connect browser-based live captioning workflows (using `MediaRecorder` / Web Audio or compatible speech APIs over HTTPS) in a dedicated web repository.
- **Offline Noise & VAD Tuning**: Evaluate Silero VAD pre-filtering (`WhisperModelCatalog.sileroVad` in `whisper_cpp_flutter_plus`) to reduce Whisper hallucinations during silence.

---

## Third-Party Acknowledgements

- [speech_to_text](https://pub.dev/packages/speech_to_text) (`7.5.0`, BSD-3-Clause)
- [whisper_cpp_flutter_plus](https://pub.dev/packages/whisper_cpp_flutter_plus) (`0.5.1`, MIT) & [ggerganov/whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT)
- [shared_preferences](https://pub.dev/packages/shared_preferences) (`2.5.6`, BSD-3-Clause)
- [flutter_launcher_icons](https://pub.dev/packages/flutter_launcher_icons) (`0.14.4`, MIT)
- [Flutter](https://flutter.dev/) & [Dart](https://dart.dev/)

---

## Author

**Yasas Pasindu Fernando**
GitHub: [@YasasPasinduFernando](https://github.com/YasasPasinduFernando)

---

## License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Yasas Pasindu Fernando.
