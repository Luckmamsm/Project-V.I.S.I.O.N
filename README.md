<div align="center">

  <img src="assets/1797086827568.png" alt="Project V.I.S.I.O.N. Banner" width="100%" />

  <br />

  <img src="assets/1797086826637.png" alt="V.I.S.I.O.N. Logo" width="120" />

  <h1>V.I.S.I.O.N.</h1>
  <p><strong>100% Offline, On-Device Neural AI Assistant for Android</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Android%20(arm64--v8a)-00E5FF?style=for-the-badge&logo=android&logoColor=060B14" alt="Android" />
    <img src="https://img.shields.io/badge/Engine-llama.cpp%20(JNI%20%2F%20C%2B%2B)-00B8D4?style=for-the-badge&logo=cplusplus&logoColor=white" alt="llama.cpp" />
    <img src="https://img.shields.io/badge/Models-GGUF%20(SmolLM2%20%2F%20Qwen2.5)-0288D1?style=for-the-badge" alt="GGUF Models" />
    <img src="https://img.shields.io/badge/Network-Zero%20Cloud%20%7C%20100%25%20Offline-00E676?style=for-the-badge" alt="Offline" />
  </p>

</div>

---

## Overview

**Project V.I.S.I.O.N.** is a native Android AI assistant powered directly by **`llama.cpp`** over C++ JNI. Designed with a real-time sci-fi telemetry HUD, it loads quantized **`.gguf`** language models directly from device storage—delivering private, zero-latency inference and voice interaction without internet access, API keys, or cloud servers.

---

## Live Interface Preview

<div align="center">
  <img src="assets/screenshot.jpg" alt="V.I.S.I.O.N. Live Offline Core HUD" width="320" />
  <br />
  <sub><em>Live on-device inference running <code>smollm2-360m-instruct-q8_0.gguf</code> on Android</em></sub>
</div>

---

## Key Features

- **100% Offline Native Inference:** Runs quantized `.gguf` models locally on Android CPUs (`arm64-v8a`) via `llama.cpp` with `-O3` native compilation.
- **Interactive Neural HUD:** Live animated plasma core visualizer paired with real-time device telemetry (**RAM %**, **CPU %**, **Battery PWR %**, **Token Speed `t/s`**, and **Local Time**).
- **Hot-Swappable AI Brains (`[ BRAIN ]`):** Pick any `.gguf` model directly from your phone's storage—no recompilation required.
- **Voice Input & British TTS (`[ VOICE ]`):** Hands-free speech recognition paired with offline text-to-speech (`gb_male`).
- **Dynamic Thread & Context Control (`[ 4T CPU ]` / `[ CLEAR ]`):** Tune CPU thread allocation (`1T`–`6T`) for 4 GB to 8 GB+ RAM devices and reset KV-cache context instantly.

---

## Recommended `.gguf` Models

| Model | Quantization | Size | Recommended Device |
| :--- | :--- | :--- | :--- |
| **SmolLM2-360M-Instruct** | `Q8_0` | ~386 MB | 4 GB RAM phones (fast English responses) |
| **SmolLM2-1.7B-Instruct** | `Q4_K_M` | ~1.06 GB | 8 GB RAM phones (stronger reasoning & dialogue) |
| **Qwen2.5-1.5B-Instruct** | `Q4_K_M` | ~1.10 GB | 8 GB RAM phones (multilingual & general tasks) |

---

## Tech Stack & Architecture

| Layer | Technology |
| :--- | :--- |
| **UI & HUD Canvas** | Kotlin, Android Jetpack, Custom 2D Waveform & Telemetry Renderer |
| **Concurrency** | Kotlin Coroutines (`SingleThreadExecutor` native dispatcher) + UTF-8 token streaming |
| **Native Bridge** | Android NDK `27.0`, CMake `3.22.1`, C++17 JNI (`vision_jni.cpp`) |
| **Inference Core** | `llama.cpp` (`ggml` CPU backend with `min_p`, repetition/presence penalties & ChatML formatting) |

---

## Quick Start

1. **Install the APK** on an `arm64-v8a` Android device.
2. **Download a ChatML `.gguf` model** (such as `SmolLM2-360M-Instruct-Q8_0.gguf` or `SmolLM2-1.7B-Instruct-Q4_K_M.gguf`) to your phone.
3. Open **V.I.S.I.O.N.**, tap **`[ BRAIN ]`**, and select your `.gguf` file.
4. Wait for **`OFFLINE CORE LIVE`** and start chatting via text or the microphone button.

---

<div align="center">
  <sub>Built by <a href="https://github.com/Luckmamsm">Luckmamsm</a> • Powered by <code>llama.cpp</code></sub>
</div>
