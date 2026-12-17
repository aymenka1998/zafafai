# Zafaf Studio AI (v2.0.0) — Local Offline AI Wedding Video Studio

> **A standalone Windows x64 desktop application combining 100% offline ONNX computer vision (`CLIP` + `YOLOS`), music beat synchronization, GPU-accelerated 4K/9:16 mastering (`NVENC`), and Premiere Pro / DaVinci Resolve timeline export — built with zero cloud uploads and strict privacy.**

---

## Problem Statement
Wedding videographers routinely process **1 to 3 hours of raw footage (`10GB–80GB`)** per event:
- Manual shot culling (filtering blurry, shaky, dark, or unusable clips) consumes hours before creative editing even begins.
- **Privacy is non-negotiable** for wedding clients; uploading private family footage to cloud AI services is often unacceptable.
- Editors need a fast local assistant that respects full manual control and integrates cleanly with **Adobe Premiere Pro** and **DaVinci Resolve**.

---

## Key Engineering Highlights

### 1. 100% Local Offline Assistive AI (ONNX inside Node.js — Zero Python Dependency)
- **Visual & Motion CV Pipeline:** Streams low-memory FFmpeg frames for scene cut detection, Laplacian focus sharpness, exposure balance, and motion stability.
- **Pre-trained Quantized ONNX Models (`@huggingface/transformers` + `onnxruntime-node`):**
  - **CLIP Vision (`clip-vit-base-patch32`, q8):** Computes semantic similarity against wedding chapter prompts (Prep, Entrance/Zaffa, Ceremony, Portraits, Dance, Cake/Finale), aesthetic estimates, and unusable/junk shot flags.
  - **YOLOS (`yolos-tiny`, q8):** Detects people, couples, and wedding cakes while extracting normalized subject center coordinates (`subjectCenterX/Y`) to drive **AI Smart 9:16 Vertical Auto-Reframing**.
  - **Model Integrity & Rollback:** Mandatory `SHA-256` manifest verification (`models_manifest.json`) before offline activation, plus atomic model pack upgrades with automatic rollback if a pack fails validation.
- **Audio Intelligence & Beat Sync:** Multi-band spectral Voice Activity Detection (`VAD`) + local BPM & onset detector (spectral flux + autocorrelation + dynamic-programming beat tracking) to snap timeline cuts to musical bars.

### 2. Semi-Automatic NLE Studio & Pro Mastering Engine
- **Full Human Editorial Control:** Interactive preview, trim In/Out, split clip at playhead, `Undo/Redo`, per-clip speed (`0.5x–2x`), audio mute, 2-pass `VidStab` stabilization, per-clip color looks, and missing-source file relinking.
- **GPU-Accelerated Mastering (`FFmpeg` + `Sharp`):**
  - Exports **4K UHD (`3840×2160`)**, `1080p`, `720p`, and **9:16 Reels (AI Reframe)** at `24/25/30/50/60 fps` (`H.264` / `HEVC`).
  - Automatic hardware encoder probing (**NVIDIA NVENC**, Intel QSV, AMD AMF) with safe CPU `libx264` fallback.
  - Custom **3D LUT (`.cube`)** grading, seamless hierarchical `xfade` transitions across arbitrary clip counts, Arabic/English SVG-to-PNG cinematic intro titles & watermarks, and true `sidechaincompress` **Audio Auto-Ducking**.
- **Pro NLE Interop:** Zero-reencode timeline export to **Adobe Premiere Pro (`xmeml v4 XML`)**, **DaVinci Resolve / Final Cut Pro (`FCPXML v1.9`)**, and **CMX 3600 (`EDL`)**.

### 3. Commercial Desktop Architecture, Security & Packaging
- **Hardened Electron Security:** `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict `127.0.0.1` loopback backend with per-session cryptographic token auth, media path allowlisting, zero external CDNs/fonts, and PII/secret log redaction.
- **Offline Cryptographic Licensing:** Standalone `Ed25519` public-key verification bound to a privacy-safe `SHA-256` hardware fingerprint (zero private keys inside the app, local 14-day/5-export trial, saved projects always remain accessible).
- **Resilient Operations:** Atomic JSON persistence in `%APPDATA%`, crash recovery, single-active-export lock, process-tree cancellation, disk-space guards, and full Windows Arabic/long-path support.

---

## Architecture Overview

```mermaid
flowchart LR
  UI["React 19 + Vite + Tailwind\n(Sandboxed Electron UI)"] <-->|"127.0.0.1 + Crypto Token"| API["Express 5 Local Server"]
  API --> CV["FFmpeg / FFprobe\nCV Quality + Audio VAD"]
  API --> ONNX["ONNX Runtime\nCLIP + YOLOS (SHA-256 Verified)"]
  API --> BEAT["Beat & BPM Engine\n(Spectral Flux + DP Grid)"]
  API --> EXP["4K / 9:16 Mastering\nNVENC GPU + LUT3D + Auto-Ducking"]
  API --> NLE["NLE Export\nPremiere XML / FCPXML / EDL"]
  API --> STORE["Atomic Store + Offline Ed25519 License\n(%APPDATA% Separated)"]
```

---

## Verified Automated QA Results (**41 / 41 Passing**)
| Suite | Checks | Coverage |
| --- | --- | --- |
| **Unit Tests** | `15 / 15` | Offline Ed25519 licensing, ONNX SHA-256 verification & rollback, PII log redaction, version consistency, crash recovery, offline audit |
| **Integration Tests** | `13 / 13` | `127.0.0.1` & `401/403` security, multi-format/corrupt ingestion, 4K analysis, Arabic paths, concurrent lock `409`, cancellation, low disk `507`, missing-source relink |
| **AI & Mastering Tests** | `7 / 7` | Offline `CLIP + YOLOS ONNX`, `119.4 BPM` beat detection (`99%` confidence), XML/FCPXML/EDL export, `NVENC` 4K UHD & 9:16 AI Reframe + 3D LUT + Arabic title + Auto-Ducking |
| **Windows Release Verification** | `6 / 6` | Clean bundle & `SHA-256` audit, Authenticode signature audit, standalone FFmpeg/FFprobe, moved Arabic-folder portability (`~1.85s` cold start) + single-instance lock, silent NSIS install/upgrade/uninstall preserving user projects |

---

## Tech Stack
`Electron` · `React 19` · `Vite` · `Tailwind CSS` · `Node.js` · `Express 5` · `FFmpeg / NVENC` · `ONNX Runtime` · `Transformers.js (CLIP & YOLOS)` · `Sharp` · `Ed25519 Cryptography` · `NSIS`

---

## Honest Engineering Scope
Zafaf Studio is engineered as a **semi-automatic, human-in-the-loop assistive editing studio**: AI scores and chapter suggestions are assistive estimates designed to save hours of rough-cut work, and human review is always recommended before final delivery. The app does not perform identity-based facial recognition, does not transcribe speech to text, and keeps model customization strictly in a separate external pipeline without collecting customer media.
