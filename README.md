# 🔊 tts-server-proxy

<div align="center" markdown="1">

<img src="docs/og-banner.png" alt="tts-server-proxy — Android system TTS engine for self-hosted Qwen3-TTS" width="720">

**A real Android system TTS engine that speaks with your own self-hosted Qwen3-TTS voices.**

Every app on your phone — readers, assistants, accessibility tools — talks with the voices
running on **your GPU, on your LAN**. No cloud, no subscriptions, no per-character fees.

![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white)
![API](https://img.shields.io/badge/API-26–35-1565C0)
![Release](https://img.shields.io/badge/release-v0.6.1-1E88E5)
![License](https://img.shields.io/badge/license-MIT-green)
![Cloud](https://img.shields.io/badge/cloud-none-success)

[Installation](#-installation) · [How it works](#-how-it-works) · [Server setup](#-server-side) · [FAQ](#-frequently-asked-questions-faq) · [Troubleshooting](#-troubleshooting)

</div>

---

## 🤔 Why

Android's built-in TTS voices are robotic, locked to Google's cloud, or missing entirely for
your language. If you run a **Qwen3-TTS** server (or any OpenAI-compatible speech endpoint)
you already have great, clonable voices — but Android apps can't use them.

**tts-server-proxy** bridges that gap: it installs as a *first-class* `TextToSpeechService`,
so it appears in **Settings → System → Languages & input → Text-to-speech output** like any
commercial engine. Whatever the system asks it to speak, it synthesizes on your server and
streams back to the app that requested it.

Use cases:

- 📚 Read e-books and articles with a cloned voice you actually like
- 🗣️ Accessibility: give your phone a family member's voice
- 🌐 Multi-language setups: one voice per language, switchable by any app
- 🔒 Keep speech **100% on your network** — nothing ever leaves your LAN

## ⚙️ How it works

```
┌──────────────┐  TextToSpeech API   ┌────────────────────┐  OpenAI-compatible   ┌─────────────────────┐
│  Any Android │ ──── bind ────────► │  tts-server-proxy  │ ──── POST ─────────► │  Your GPU server    │
│  app         │ ◄── PCM 16-bit ──── │  (system engine)   │ ◄── WAV/MP3 ──────── │  Qwen3-TTS          │
└──────────────┘                     └────────────────────┘  /v1/audio/speech    └─────────────────────┘
```

The app speaks OpenAI's audio-speech dialect:

```json
POST {endpoint}/v1/audio/speech
{
  "model":  "qwen3-tts-1.7b_G0",
  "voice":  "clone:VoceItalianaAdulta",
  "input":  "Text to speak",
  "response_format": "wav"
}
```

- **Native WAV → PCM** path with zero transcoding; MP3 (or anything `MediaCodec` plays) is
  decoded automatically as a fallback.
- **One model = one Android voice.** Configure as many as you want, per language; apps pick
  them with the standard voice picker.
- **Cold-start proof**: if your server is asleep, the engine waits (wake-on-LAN + boot +
  model load can take minutes — read timeout is 420 s), runs as a **foreground service**
  while synthesizing so Android can't kill it with the screen off, and **retries
  automatically** on server errors (HTTP 5xx) and quick network blips — up to 6 attempts
  with a growing backoff, because a GPU box waking from sleep can crash its first spawns.
- Requests are cancelled silently — no scary "Speech engine problem" dialogs.

## 📱 Installation

### Option A — prebuilt APK

1. Grab `tts-server-proxy-v0.6.1.apk` from the [latest release](../../releases/latest)
   (or from [`apk/`](apk/) in this repository).
2. Install it (allow "install unknown apps" if asked).
3. Open the app: endpoint, model and voice come **pre-filled with a sensible default** —
   edit them, paste your API key, tap **💾 Save configuration**.
4. Select the engine:
   *Settings → System → Languages & input → Text-to-speech output → **tts-server-proxy***
5. Hit **🔊 Test synthesis** inside the app and listen. 🎧

> The engine also works **before you ever open the app**: if no configuration is found,
> built-in defaults are used, so a fresh install (or a reboot) keeps talking.

### Option B — build from source

```bash
git clone https://github.com/manu69x/tts-server-proxy.git
cd tts-server-proxy
export ANDROID_HOME=/path/to/android-sdk
gradle :app:assembleRelease          # or :app:assembleDebug for a debug build
```

Requirements: JDK 17, Android SDK 35, Gradle 8.10+ (AGP 8.6). Release builds expect
`app/keystore.properties` + `app/release.keystore.jks` (not committed — see below);
debug builds work out of the box.

## 🖥️ Server-side

Any endpoint that accepts OpenAI-style `/v1/audio/speech` and returns WAV/MP3 audio will
work. The stack this app was built and tested against:

```
Android phone
  → Phoenix        (wake-on-LAN proxy, OpenAI-compatible front door)
  → llama-swap     (model router / pool, GPU instances)
  → Qwen3-TTS      (FastAPI serving Qwen3-TTS 0.6B/1.7B models on one or more GPUs)
```

You don't need all of that — a single FastAPI service exposing `/v1/audio/speech` is enough.
Quick sanity check from any machine on the LAN:

```bash
curl -X POST http://YOUR_SERVER:PORT/v1/audio/speech \
  -H "Content-Type: application/json" -H "Authorization: Bearer sk-..." \
  -d '{"model":"qwen3-tts-1.7b_G0","voice":"clone:MyVoice","input":"hello","response_format":"wav"}'
```

### No Linux box? Ready-made compatible servers

Any OpenAI-compatible `/v1/audio/speech` server works — including **native
Windows options** that need nothing but a double-click:

| Server | Difficulty | GUI | Cloning | Italian | Docs |
|---|---|---|---|---|---|
| **Chatterbox-TTS-Server** | ★☆☆ Easy (Windows portable, zero install) | ✅ | ✅ | ✅ | [guide](docs/servers/chatterbox-tts-server.md) |
| **Kokoro-FastAPI** | ★★☆ Medium (Windows/uv or Docker) | ✅ | ❌ preset voices | ✅ | [guide](docs/servers/kokoro-fastapi.md) |
| **AllTalk TTS V2** | ★★☆ Medium (Windows setup script) | ✅ | ✅ XTTS | ✅ | [guide](docs/servers/alltalk-tts-v2.md) |
| **Qwen3-TTS on Linux** | ★★★ Advanced | ❌ | ✅ zero-shot | ✅ | [guide](docs/servers/qwen3-tts-linux.md) |

Full comparison + per-server install instructions and the exact app config:
**[docs/servers/README.md](docs/servers/README.md)**.

## 🖼️ Screenshots

| Configuration | Synthesis test | Diagnostics |
|---|---|---|
| ![Configuration](docs/screenshots/main.png) | ![Test](docs/screenshots/test.png) | ![Diagnostics](docs/screenshots/diagnostics.png) |

Material 3 UI, follows system dark mode. One model in the list = one voice in Android's
voice picker.

## 🧰 Features

- ✅ Genuine system TTS engine (`TextToSpeechService`, `BIND_TEXT_TO_SPEECH_ENGINE`)
- ✅ Android 8.0+ (API 26), tested on Android 15/16
- ✅ Unlimited models/voices, per-language, switchable from any app
- ✅ Material 3, dark mode, zero-clutter setup with working defaults
- ✅ Foreground service + progress notification during synthesis
- ✅ Always-on engine: starts at boot and is restarted after a kill (frozen-engine fix)
- ✅ Automatic retry on server errors and quick network blips (6 attempts, growing backoff)
- ✅ Default voice selectable for apps that only set a language
- ✅ Config backup/restore via `adb push` (one-tap import in the Diagnostics screen)
- ✅ In-app service log (works even on ROMs where `logcat` is disabled)
- ✅ API key stored only on the device, sent as `Authorization: Bearer`
- ✅ Zero telemetry, zero cloud

## ❓ Frequently asked questions (FAQ)

### What is tts-server-proxy?
tts-server-proxy is a free, open-source Android system text-to-speech (TTS) engine — a
drop-in `TextToSpeechService` that appears in Android's Text-to-speech settings — backed by
your own self-hosted Qwen3-TTS or any OpenAI-compatible `/v1/audio/speech` server on your
LAN. It has no cloud dependency and no per-character fees.

### How do I install tts-server-proxy on Android?
Download `tts-server-proxy-v0.6.1.apk` from the [latest release](../../releases/latest) (or
the `apk/` folder), install it, open the app and configure your endpoint, model, voice and
API key, then select **tts-server-proxy** under Settings → System → Languages & input →
Text-to-speech output. The full steps are in [Installation](#-installation).

### Which TTS servers work with tts-server-proxy?
Any server that accepts OpenAI-style `POST /v1/audio/speech` requests and returns WAV or
MP3 audio: Qwen3-TTS via FastAPI or llama-swap, Chatterbox-TTS-Server, Kokoro-FastAPI,
AllTalk TTS V2 and others. The app auto-detects WAV and decodes MP3 (or anything
`MediaCodec` can play).

### Is tts-server-proxy free? Does it need the cloud or an account?
Yes, it is free and open source (MIT). It has no telemetry, no cloud and no account; text,
audio and your API key stay on your phone and your LAN. An API key is only needed if your
own server requires one.

### Which Android versions does tts-server-proxy support?
Android 8.0 (API 26) or newer, tested on Android 15 and 16. It uses the standard Android
`TextToSpeechService` API, so any reader, browser, navigation or accessibility app can use
it.

### Can I use my own cloned voices with tts-server-proxy?
Yes — voice cloning is handled by the TTS server you connect (for example Qwen3-TTS or
Chatterbox). In tts-server-proxy, one model in your list becomes one Android voice,
selectable per app or as the default voice.

### Why does the first sentence take 10 seconds or more?
Your server may be waking from sleep or loading the model (cold start); the engine waits up
to 420 seconds and retries HTTP 5xx errors with exponential backoff. Later requests are fast
(a few seconds).

### How do I build tts-server-proxy from source?
Install JDK 17, Android SDK 35 and Gradle 8.10+, clone the repository and run
`gradle :app:assembleRelease` (or `:app:assembleDebug` for a debug build). Release builds
need `app/keystore.properties` and `app/release.keystore.jks`, which are not committed;
debug builds work out of the box.

## 🚑 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Engine doesn't appear in the TTS list | Reboot once after install; the engine registers itself — no account needed |
| First synthesis takes 10 s–3 min | **Cold start**: the server wakes and loads the model. Next requests are fast (~3 s) |
| "Speech engine problem" dialog | Update to ≥ v0.6.0: the engine starts at boot and is restarted after a kill, and cancelled requests are silent. If it still shows up, your ROM force-stopped the engine — open the app once and check the **Keep the engine alive** card |
| No audio on some servers | The app auto-detects MP3 and decodes it; ensure the endpoint returns valid audio |
| Wrong voice used by default | Pick it under **Default voice** in the app (what apps that only set a language get). Without one, the **first model matching the requested language** is used |
| Need to see what's happening | Open **Diagnostics** → *📄 debug.log*: the service logs every synthesis step there |

## 🔐 Privacy & security

Speech, text and API key never leave your LAN. HTTP is used in cleartext by design — run it
on a network you trust (or wire up TLS on your front proxy). Signing keys are **not** in this
repository: `app/keystore.properties` and `app/release.keystore.jks` are gitignored; generate
your own with `keytool` to sign your builds.

## 📄 License

[MIT](LICENSE) — © 2026 Emanuele Viani

---

<div align="center" markdown="1">

Built with 🎧 by [@manu69x](https://github.com/manu69x) — voices by [Qwen3-TTS](https://github.com/QwenLM/Qwen3), routing by [llama-swap](https://github.com/mostlygeek/llama-swap).

Another project by the same author: [**Battery Test**](https://batterytest.altervista.org) — measure your laptop's real battery life with a server-verified test. Free, no registration.

</div>
