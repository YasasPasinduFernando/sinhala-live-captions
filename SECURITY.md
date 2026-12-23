# Security & Privacy Policy

## Privacy Architecture

Sinhala Live Captions is designed as an assistive tool with minimal data footprint:

- **No backend, user accounts, or analytics**: The app does not include telemetry SDKs, user logins, or developer-operated cloud servers.
- **No stored audio or transcripts**: Captions remain in memory only for the active session and are discarded when cleared or when the app exits.
- **Minimal local preferences**: Only UI and mode preferences (`caption_font_size`, `theme_preference`, `high_contrast`, `recognition_mode`, `whisper_model_id`) are saved locally via `shared_preferences`.
- **Explicit microphone activation**: `RECORD_AUDIO` permission is requested only when the user taps **Start** (`ආරම්භය`), never automatically on app launch. Leaving or backgrounding the app stops an active listening session.

### Network & Audio Routing by Mode

| Mode | Audio Leaves Device? | Network Required? | Details |
| --- | --- | --- | --- |
| **Device Recognition (`si-LK`)** | **Yes (via Android OS speech service)** | **Yes** (typically required by Google Speech Services) | Uses Android's `SpeechRecognizer` (`LiveSinhalaRecognizer.kt`) / `RecognizerIntent` targeting Google's installed speech service (`com.google.android.googlequicksearchbox` or system default). Audio handling follows your device's Google speech service settings. |
| **Offline Whisper (`whisper.cpp`)** | **No (after model download)** | **Only during manual model download** | Transcription runs locally on-device via `whisper_cpp_flutter_plus`. Network access is used only when the user explicitly downloads `ggml-tiny.bin` or `ggml-base.bin` from Hugging Face in Settings, verified by SHA-256 checksum before use. |

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.0.0` (preview) | Yes |

## Reporting a Vulnerability

If you discover a security or privacy issue (such as unintended microphone retention, credential exposure, unsafe file handling, or model checksum bypass):

1. **Do not** open a public GitHub issue with exploit details.
2. Contact the maintainer privately via GitHub (`@YasasPasinduFernando`) or open a [GitHub Security Advisory](https://github.com/YasasPasinduFernando/sinhala-live-captions/security/advisories/new) on this repository if enabled.
3. Include a clear description, affected file paths or Android version, and reproduction steps.

We will acknowledge reports and work on a verified patch promptly.
