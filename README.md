## System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│  Desktop UI  ·  Tauri 2 + React 19 + TypeScript + Tailwind 4         │
│  Studio / Voice Library / Batch / History / Models / Settings / Auth │
└───────────────────────────────┬──────────────────────────────────────┘
           127.0.0.1 random port + startup random token (HTTP + SSE)
┌───────────────────────────────┴──────────────────────────────────────┐
│  Application Services  ·  Python 3.11 + FastAPI + SQLAlchemy/SQLite  │
│  TTS Queue · Staged Scheduling · Cache · Preview · History · License │
└───────────────────────────────┬──────────────────────────────────────┘
┌───────────────────────────────┴──────────────────────────────────────┐
│  Dual Inference Provider                                             │
│  1) Local Engine: VoxCPM2/1.5/0.5B + SenseVoice ASR + ZipEnhancer    │
│  2) Cloud API: OpenAI-compatible TTS (zero local weights, no GPU)    │
│  3) Dev Engine: MockEngine (full pipeline testing without weights)   │
└───────────────────────────────┬──────────────────────────────────────┘
        Local Storage  SQLite · Audio · Voices · Model Cache · Logs
```

---

## Core Features

| Module | Description |
| --- | --- |
| **Voice Studio** | Unified interface for **Voice Design / Controllable Cloning / Ultimate Cloning**, with parameter controls, seed reproducibility, real-time SSE progress, and WaveSurfer waveform playback |
| **Dual-Engine Switching** | Switch freely between the **local VoxCPM engine** and **OpenAI-compatible cloud APIs** in "Settings → AI Provider" (API mode provides pure TTS only, without cloning or auto-transcription) |
| **Voice Asset Library** | Upload or import from history, filter by tags and categories, and run auto-transcription; retains full reference audio for cloning while generating a separate `preview.wav` clip of up to 5 seconds |
| **Batch Synthesis Queue** | Splits long text by blank lines, lines, or sentences; executes sequentially in a queue with one-click retry for failed items and atomic ZIP export |
| **History & Native Export** | SQL-backed filtering and pagination, multi-select batch deletion (automatic rollback of staged files on database errors), native OS save dialog, and orphan audio recovery |
| **Model & VRAM Management** | Manual download and local import for VoxCPM2 / 1.5 / 0.5B and auxiliary models (SenseVoiceSmall / ZipEnhancer); selecting a model does not pre-allocate VRAM, and VRAM is released automatically when tasks finish with auto-recovery on the next run |
| **Staged Resource Scheduling** | Assigns per-stage devices based on live CPU, RAM, and VRAM budgets; supports **Desktop Smoothness Priority** and **Generation Speed Priority** without cropping audio or reducing sampling quality |
| **Offline Perpetual License (V1.x)** | Ed25519-based single-machine offline activation (machine code `OVMC1-…` → activation code `OV1.…`); the installer embeds only the verification public key and validates fully offline |
| **Static Website & Deployment Bundle** | `website/` provides a dark responsive static site matching the desktop UI (320px–2560px, with live waveform/VU animations and SHA-256 verification), ready to package in one step for Baota Nginx or GitHub Pages |

### Three Local Generation Modes

| Mode | Input | Prompt Construction |
| --- | --- | --- |
| **Voice Design** | Target text + voice description (gender / age / emotion / speed / dialect) | `(control description)target text`, no reference audio needed (requires VoxCPM2) |
| **Controllable Cloning** | Reference audio + optional style control instruction | `(control description)target text` + `reference_wav_path` |
| **Ultimate Cloning** | Reference audio + transcript (auto-transcribable via SenseVoiceSmall) | `prompt_wav_path` + `prompt_text` (control instruction disabled) |

---

## Security & Compliance

- **Local Data Boundary**: During local inference, all reference recordings, generated audio, databases, and model weights remain inside the local data directory and are never uploaded to external servers; when using a third-party API, requests go strictly to the endpoint configured by the user.
- **Local Interface Isolation**: The backend binds only to loopback address `127.0.0.1` with a fresh random session token on every startup; any request without a valid token is rejected with `401`.
- **Voice Cloning Compliance**: Voice cloning must only be used for your own voice or voices with explicit authorization; comply with local laws and label AI-generated content when publishing synthesized audio.
- **Open-Source License**: The upstream inference engine [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) is released under the Apache-2.0 license; see [`LICENSE`](./LICENSE) for details.
