<div align="center">

<img src="assets/hologram-live.gif" width="320" alt="Harvey's hologram cycling through its states: idle, listening, thinking, speaking, interrupted, music and sleeping"/>

# Harvey: a personal AI assistant for the cloud, the PC and the phone

**Talk to it, type to it, and let it run your day: answers, music, reminders, mail, your PC and your phone. One assistant across every device.**

### [▶ Try the live demo](https://harvey-demo.cora-worker.workers.dev)

*The real Harvey interface, in any browser on any PC or phone. 10 minutes and 50 requests per visit, with no sign-up.*

![Cloudflare Workers](https://img.shields.io/badge/cloud-Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React-3178C6?logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/PC%20app-Tauri%20%2F%20Rust-000000?logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/phone-Android%20%2F%20Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Python](https://img.shields.io/badge/offline%20engine-Python-3776AB?logo=python&logoColor=white)
![Cost](https://img.shields.io/badge/running%20cost-%E2%82%B90%20(free%20tiers)-brightgreen)

</div>

> **This is a showcase repository.** The source code is private and **available for review on request** (contact details at the end).

---

## Contents

- [What Harvey is](#what-harvey-is)
- [See it working](#see-it-working)
- [What it can do](#what-it-can-do)
- [How it works](#how-it-works)
- [The model router: fast, free and resilient](#the-model-router-fast-free-and-resilient)
- [Voice](#voice)
- [Security model](#security-model)
- [Cora, Harvey's sub-agent](#cora-harveys-sub-agent)
- [The offline engine](#the-offline-engine)
- [The live demo: how it stays safe](#the-live-demo-how-it-stays-safe)
- [Numbers](#numbers)
- [Tech stack](#tech-stack)
- [History](#history)

---

## What Harvey is

Harvey is a personal assistant built as a system, not a chat window:

- **A brain in the cloud.** It runs on Cloudflare's edge, is always on, and is the same Harvey from every device.
- **A PC app.** A floating hologram, a dedicated talk key and native control of Windows.
- **A phone app.** It reports the phone's condition and reads WhatsApp messages Harvey should know about.
- **A browser app** (the Control Center) that works on any computer or phone.
- **Cora**, a sub-agent that runs the study and interview side. Harvey supervises Cora and keeps it secure.
- **An Offline switch** on the PC that moves Harvey to a fully local engine (brain, voice and listening on the PC) and syncs memories, reminders and chat back when it's switched off.

Everything runs on **free tiers**: the cost of running Harvey is ₹0.

<p align="center"><img src="assets/command-center.png" alt="Harvey's Command Center: hologram, approvals, devices and the daily brief"/></p>

---

## See it working

**Ask, and it acts.** Live weather, a reminder that pops up when due, and a PC command, all in one conversation:

<p align="center"><img src="assets/chat-demo.gif" alt="Asking Harvey for the weather, a reminder and a PC action"/></p>

| Chat with live tools | Music in the built-in player |
|---|---|
| <img src="assets/chat.png" alt="Chat"/> | <img src="assets/music.png" alt="Music player"/> |

| Work: website health for any site | Cora, supervised by Harvey |
|---|---|
| <img src="assets/work.png" alt="Work tab"/> | <img src="assets/cora.png" alt="Cora tab"/> |

| Exams: forms, dates and fees | Skills |
|---|---|
| <img src="assets/exams.png" alt="Exams tab"/> | <img src="assets/skills.png" alt="Skills"/> |

| Devices: PC, phone and browser | WhatsApp assistant |
|---|---|
| <img src="assets/devices.png" alt="Devices"/> | <img src="assets/whatsapp.png" alt="WhatsApp"/> |

| Security | Settings and accessibility |
|---|---|
| <img src="assets/security.png" alt="Security"/> | <img src="assets/settings.png" alt="Settings"/> |

**On the phone:** the same app, sized for one hand.

<p align="center">
  <img src="assets/phone-home.png" width="260" alt="Harvey on a phone: Command"/>
  &nbsp;&nbsp;
  <img src="assets/phone-chat.png" width="260" alt="Harvey on a phone: Chat"/>
</p>

<sub>Screenshots are from the public demo, so devices, mail, WhatsApp and Cora show sample data.</sub>

---

## What it can do

| Area | What Harvey does |
|---|---|
| **Conversation** | Natural answers with memory of what matters to you, plus a daily brief (weather, mail, calendar, news) at a time you choose |
| **Live information** | Weather and forecasts, news by topic, web search, Wikipedia, dictionary, currency conversion, and reading any web page |
| **Music and video** | Plays at once from favourites shared with Cora, then a playlist; finds songs and videos; pause, resume and skip by voice; the hologram switches to a gold-and-rose music state |
| **Your day** | Reminders, notes, study tracking and scheduled tasks ("every weekday at 9, brief me") |
| **PC control** | 83 native actions and queries: apps, windows, tabs, volume, brightness, dark mode, Wi-Fi, files, downloads, clipboard, screenshots, accessibility tools, and starting or stopping local projects |
| **Seeing the PC** | Reads and describes the screen, summarises the open document or PDF, and answers questions about selected text |
| **Phone** | Battery, network and the app in front; WhatsApp messages from chats you choose (listen, reply or ignore, per chat) |
| **Google** | Gmail summaries, reading, reply drafts (sending needs your approval) and Google Calendar |
| **Exams** | One box per exam with form dates, exam dates and fees, checked daily from official pages; reminders only for exams you've applied to |
| **Work** | Live up/down checks of every deployed project, and one-click start, stop or open for local copies |
| **Cora** | Ask Cora about the study platform and interview practice, and watch Cora's health and security |
| **Telegram** | The same Harvey through a private bot, including voice notes |

---

## How it works

```mermaid
flowchart LR
    subgraph Devices
        PC[PC app<br/>Tauri / Rust<br/>hologram, talk key,<br/>83 native actions]
        PH[Phone app<br/>Android / Kotlin<br/>status, WhatsApp]
        WB[Control Center<br/>React, any browser]
        TG[Telegram bot]
    end
    subgraph Cloud["Cloudflare edge (free tier)"]
        W[Worker<br/>API, sign-in, approvals]
        DO[Durable Object 'Brain'<br/>agent loop, live device links<br/>hibernating WebSockets]
        D1[(D1<br/>sealed messages,<br/>memories, tasks, audit)]
        KV[(KV<br/>settings)]
        CR[Cron, every minute<br/>reminders, briefs, automations]
        RT[Model router]
    end
    subgraph Models["Free model providers"]
        G[Groq<br/>one account]
        GM[Gemini<br/>one key]
        OR[OpenRouter]
        WA[Workers AI]
    end
    CO[Cora<br/>sub-agent Worker]

    PC <-- WebSocket --> DO
    PH <-- WebSocket --> DO
    WB --> W
    TG --> W
    W --> DO
    DO --> D1
    W --> KV
    CR --> DO
    DO --> RT
    RT --> G & GM & OR & WA
    RT -. free limit reached:<br/>switch to offline .-> PC
    DO -- service binding,<br/>shared secret --> CO
```

**A request's path:**

1. **Shortcuts.** Simple things ("what time is it", "thanks", "hello") are answered by code in about a second, with no model call. Common one-tool requests ("my reminders", "the weather", "today's news") run the tool straight away and need one small model call instead of two.
2. **Classification.** The request is sorted into a lane: fast, main, private or deep.
3. **Picking tools.** Harvey sends the model only the tools this request needs. A small core set is always offered; the PC, work, web, Google and media groups are added by what the request mentions. Smaller prompts mean faster answers and fewer rate limits.
4. **The agent loop.** The model calls tools, Harvey runs them and returns the results, for up to a few steps, and the answer streams back word by word.
5. **Device actions.** These travel to the PC or phone over their live link and wait for the device to confirm "done". Harvey never claims an action happened unless the device reports it did.

---

## The model router: fast, free and resilient

Harvey uses **only free model tiers**, with **one account per provider**: the fallback is a different provider, never a second account of the same one (that would break the providers' terms). The router makes that dependable:

- **Lanes:** each kind of work has its own order of providers.
- **Health scores:** each model's speed, recent failures and quota use decide which is tried first.
- **Cooldowns:** a rate limit puts that model on cooldown for exactly as long as the provider says to wait.
- **Fallback:** when every privacy-safe provider is busy, Harvey still answers simple questions without your private context, rather than failing.
- **Thought signatures** for Gemini's tool calls are kept and sent back.
- **Private lane:** requests carrying memories or chat history only go to providers that don't train on prompts.
- **Saving the free allowance:** shortcuts with no model call, cached results (a forwarded message is sorted once, a shared link described once), shorter prompts (old messages and long tool results are trimmed), and a queue for background work: notes on busy WhatsApp chats are written once the chat goes quiet, one call per burst, and background jobs stop at 60% of a provider's daily allowance so the rest is kept for the owner.
- **Free limit reached:** when every provider is out for the day, Harvey says so plainly, and the PC app switches to the offline engine.

Typical times on the live system: simple questions in **1–4 s**, the time in about **1 s**, and speech recognition in **about 0.5 s** for a 4-second sentence.

---

## Voice

| | Online | Offline engine |
|---|---|---|
| **Talk key** | Insert on the PC (hold to talk, tap for hands-free), or the mic button anywhere | Wake word "Harvey" and the same Insert key |
| **Speech to text** | Whisper large-v3 on Groq, about 0.5 s | Parakeet TDT 0.6B on-device, with Whisper Base as a second opinion |
| **Voice** | A neural British voice ("Ryan") | Kokoro neural TTS on-device |
| **Barge-in** | Speak or press Esc to cut Harvey off | Say "Harvey" mid-sentence, 0.1 ms median stop |
| **While talking** | Other apps' audio is lowered or paused, then restored | Same |

Harvey has explicit states: idle, listening, thinking, speaking, interrupted, sleeping, recovering, offline and music. The hologram shows every one of them, on the PC as a floating ring and in the app as the centrepiece.

<p align="center"><img src="assets/hologram-states.png" alt="Hologram states"/></p>

---

## Security model

Harvey can act on a real PC, read mail and see WhatsApp, so security is designed in, not added on:

- **One owner.** Sign-in is with Google for a single allowed account, plus **TOTP device trust**: a new device needs a one-time code before it can do anything.
- **Device pairing.** The phone and PC pair with short-lived codes. Each device holds its own token, kept encrypted on Android in the system keystore.
- **Risk levels per tool**, decided by code, never by the model:
  - *read* runs directly;
  - *draft* prepares but doesn't send;
  - *public* actions (sending mail or messages, risky PC actions) always raise an **approval card** you must tap.
- **The untrusted-content rule.** Once a turn has read outside text (a web page, an email, the screen), calls, messages and raw links are refused for the rest of that turn. A web page can't instruct Harvey to send something.
- **Sealed data.** Chat history, chat names and messages are encrypted at rest. WhatsApp chats are looked up by a keyed hash, so the database never holds a readable name.
- **Least privilege between devices.** A phone can only ask the PC for safe things; risky PC actions only come from the owner's own approved devices.
- **Audit log** of every turn and tool call, with time, outcome and duration.

---

## Cora, Harvey's sub-agent

Cora is a separate assistant (its own Worker and app) that runs the **study platform and interview practice** side, and is the assistant on phones. Harvey is Cora's **manager and security officer**:

- Harvey reaches Cora over a **private service binding** with a shared secret, never across the public internet.
- The **Cora tab** shows Cora's health (site, requests, failures, builds and devices), its **refused access attempts** and its activity timeline.
- **Ask Cora** sends questions about the platform and interview practice straight to the sub-agent; Harvey can also ask Cora on your behalf mid-conversation.
- A wrong key is refused and logged, and shows up in the Cora tab.

**Try Cora:** [live demo](https://cora-demo.cora-worker.workers.dev), with an interview, a coach and a report card · [Cora's showcase](https://github.com/PushkarSingh0074/Cora)

---

## The offline engine

The original Harvey was a fully local Python assistant. It lives on as Harvey's **offline engine**: the PC app's Offline switch starts it in the background, with no second window, and the Insert key then talks to it. Offline means fully offline (no online model, voice or web lookups), and memories, reminders and chat sync with the cloud both ways.

- On-device pipeline: openWakeWord, Silero VAD, Parakeet TDT, Kokoro TTS and CAM++ speaker verification.
- A light local Qwen3-0.6B brain (llama.cpp), loaded only when needed, freed after 2 idle minutes, and never loaded when the PC is short of memory.
- **Command recovery:** a normaliser and recovery layer took a regression corpus of misheard commands from **84% to 100%** handled correctly, while the corpus grew from 153 to 354 cases.

<p align="center">
  <img src="assets/command-accuracy.png" width="48%" alt="Command accuracy before and after command recovery"/>
  <img src="assets/latency.png" width="48%" alt="Barge-in and response latency"/>
</p>

---

## The live demo: how it stays safe

The [demo](https://harvey-demo.cora-worker.workers.dev) is the **same app**, built in demo mode and served by a small separate Worker:

- **Every tab, for anyone:** chat, voice in and out, weather, news, search, Wikipedia, currency and music are real; the Work tab checks **any public website** for real (up or down, response time) with a 24-hour chart; Exams, Music, WhatsApp and Cora show neutral sample data.
- **Sample data where a stranger mustn't reach the owner's things:** a virtual PC and phone, mail, calendar, WhatsApp, Cora and security. Each answer says so.
- **Isolation:**
  - Your chat, notes and reminders stay **in your browser**.
  - The demo API can't read Harvey's own data.
  - Visitors' addresses are kept only as a salted daily hash.
- **Limits:**
  - 10 minutes and 50 requests a session, and 3 sessions a day per visitor.
  - A daily cap for all visitors.
  - A separate share of the voice service.

---

## Numbers

| | |
|---|---|
| **Tools** | 45 agent tools and 83 native PC actions and queries |
| **Devices** | PC (Windows), Android phone, any browser and Telegram |
| **Models** | 4 free providers, one account each, with health-scored routing |
| **Cloud tests** | 365 automated tests (Vitest) on the Worker |
| **Offline engine tests** | 3,700+ pytest tests |
| **Updates** | The PC and phone apps build in CI and update themselves from Harvey's own site |
| **Running cost** | ₹0 (free tiers only) |

---

## Tech stack

**Cloud:** `Cloudflare Workers` · `Durable Objects` · `D1` · `KV` · `Workers AI` · `TypeScript` · `Vitest`
**Apps:** `React` · `Vite` · `Tauri 2 (Rust)` · `Android (Kotlin, OkHttp, Keystore)`
**Models:** `Groq (gpt-oss, Whisper large-v3)` · `Google Gemini` · `OpenRouter` · `Llama 3.3 on Workers AI`
**Offline engine:** `Python` · `llama.cpp + Qwen3-0.6B` · `Parakeet TDT` · `Kokoro TTS` · `Silero VAD` · `openWakeWord` · `CAM++` · `ONNX Runtime`
**Delivery:** `GitHub Actions` (PC and phone builds) · self-hosted update channel

---

## History

- **v1 (2026):** a local-first Python voice assistant for Windows, with 141 capabilities, an on-device voice pipeline and a Pillow-rendered hologram.
- **v2 (Dec 2026):** rebuilt cloud-first, so one Harvey works across the PC, the phone and the browser. It added the model router, device links, approvals, sealed data, Cora as a supervised sub-agent and the public demo. v1 became the offline engine.

---

## Author

**Pushkar Singh**, B.Tech CSE (Data Science) '27, Galgotias College of Engineering and Technology

- Portfolio: https://pushkarsingh0074.github.io/Portfolio/
- LinkedIn: https://www.linkedin.com/in/pushkar-singh-048458285/
- Email: hks20071979@gmail.com
