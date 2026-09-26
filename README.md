<div align="center">

<img src="assets/hologram.gif" width="360" alt="Harvey's live hologram cycling through its states"/>

# Harvey: Local-First Voice AI Agent for Windows

*The hologram above is Harvey's real desktop frontend, rendered by its own engine as it moves through sleeping, idle, listening, processing, speaking and interrupted.*

</div>

Harvey is a desktop voice assistant that runs on your own PC. Say "Harvey", speak a command, and he does it:

- opens and closes apps
- controls YouTube, Crunchyroll, VLC and local media
- manages reminders and tasks
- reads documents and the screen
- answers questions

In total he has **141 registered capabilities**.

**Your voice never leaves the machine.** Wake word, voice activity detection, speech-to-text, speaker verification and text-to-speech all run locally.

> **Note:** This is a showcase repository. The source code is private and **available for review on request**. Contact me at hks20071979@gmail.com or on [LinkedIn](https://www.linkedin.com/in/pushkar-singh-048458285/).

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-Qwen3--1.7B-black)
![Tests](https://img.shields.io/badge/tests-3%2C700%2B%20pytest-brightgreen)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white)
![Privacy](https://img.shields.io/badge/voice-100%25%20on--device-orange)

---

## At a glance

| | |
|---|---|
| **Capabilities** | 141 registered tools and actions |
| **Codebase** | 63,000+ lines of Python |
| **Testing** | 3,700+ pytest tests, with no microphone, speakers or network needed |
| **Privacy** | The whole voice pipeline runs locally, and the local LLM works offline |
| **Safety** | Every action from voice, text or UI passes through the same security chain |
| **Hardware** | Runs on CPU. An optional NVIDIA GPU with 4 GB of VRAM is enough to accelerate it |

---

## Architecture

```mermaid
flowchart LR
    M[Microphone] --> W[Wake word<br/>openWakeWord]
    W --> V[VAD<br/>Silero]
    V --> S[STT<br/>Parakeet TDT · Whisper fallback]
    S --> N[Normaliser +<br/>command recovery]
    N --> R[Reasoner / planner]
    R --> C[Capability resolver]
    C --> SA[Security authority]
    SA --> CP[Confirmation policy]
    CP --> EG[Execution guard]
    EG --> T[Tool registry<br/>141 capabilities]
    T --> TTS[Kokoro TTS<br/>with barge-in]
    TTS --> SP[Speakers]
    R -.->|open-ended questions| B[Brain<br/>local Qwen3-1.7B on llama.cpp<br/>optional online fallback]
```

**No path can reach a tool without passing the capability resolver, the confirmation policy and the execution guard.** The LLM is a conversational brain, not an unchecked executor.

---

## The hologram frontend

Harvey's desktop UI is a live hologram that shows exactly what the agent is doing. It is rendered in pure Pillow with cached, pre-rendered layers, which brought it down from about 30 ms of CPU per frame to a few primitives per frame.

<img src="assets/hologram-states.png" alt="Hologram states: sleeping, idle, listening, processing, speaking, interrupted"/>

---

## Measured results

These are from Harvey's own benchmark suite.

**Command recovery.** Speech recognition often mishears commands, for example "Harvey *valium fifty*" or "*crunchy road*". A normaliser and command-recovery layer took the regression corpus from **84% to 100%** of commands handled correctly, while the corpus grew from 153 to 354 cases.

<img src="assets/command-accuracy.png" alt="Command accuracy before and after command recovery"/>

**Barge-in and responsiveness.** Saying "Harvey" while he is talking stops speech in **0.1 ms** (median), and a command is fully handled in **about 60 ms** (median) after recognition.

<img src="assets/latency.png" alt="Barge-in and response latency"/>

---

## Security model

| Level | Examples | Behaviour |
|---|---|---|
| **SAFE / LOW** | open an app, play media, check the time | Runs directly |
| **HIGH** | close apps, delete files, send messages or e-mail | Needs explicit confirmation, plus your **verified voice** when speaker verification is enrolled |
| **IRREVERSIBLE** | destructive actions | Always blocked |

The learning system only adjusts routing data. It never changes code, permissions or the security chain.

---

## Engineering highlights

- **On-device voice pipeline.** openWakeWord, then Silero VAD, then Parakeet TDT 0.6B speech-to-text (with a faster-whisper fallback), then Kokoro neural TTS. You can interrupt Harvey mid-sentence by saying "Harvey stop".
- **Speaker verification.** Neural voice embeddings (CAM++) make sure only the owner can run HIGH-security voice commands. The voiceprint never leaves the PC.
- **Offline-first.** A background connectivity monitor tracks ONLINE, DEGRADED and OFFLINE. When offline:
  - the brain switches to the local Qwen3 model
  - weather and definitions answer from cache
  - every voice feature keeps working
- **Model residency management.** RAM and VRAM budgets decide which models stay loaded, with CPU (ONNX) and GPU (PyTorch) voice backends.
- **Integrations.**
  - Playwright browser automation
  - Gmail and Telegram, set up with your own credentials and stored locally
  - Florence-2 for reading the screen
  - MiniLM embeddings for memory and semantic matching
  - SQLite-backed memory
- **Desktop UI.** An animated hologram and a Control Center, with global hotkeys (Ctrl+Shift+V to wake, Ctrl+Shift+X to stop everything).
- **Custom wake word.** Includes a training pipeline for a personal "Harvey" wake-word model.

---

## Tech stack

`Python` · `llama.cpp` · `Qwen3-1.7B` · `Parakeet TDT` · `faster-whisper` · `Kokoro TTS` · `Silero VAD` · `openWakeWord` · `CAM++ speaker verification` · `Florence-2` · `MiniLM` · `ONNX Runtime` · `PyTorch` · `Playwright` · `SQLite` · `pytest`

---

## Author

**Pushkar Singh**, B.Tech CSE (Data Science) '27, Galgotias College of Engineering and Technology

- Portfolio: https://pushkarsingh0074.github.io/Portfolio/
- LinkedIn: https://www.linkedin.com/in/pushkar-singh-048458285/
- Email: hks20071979@gmail.com
