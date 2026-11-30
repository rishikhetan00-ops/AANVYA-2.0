# ⚙️ AANVYA 2.0

### A Cross-Platform Personal AI Assistant — by Rishi Khetan

---

## ✨ Overview

**AANVYA 2.0 is a voice-first desktop AI assistant with a face.** A holographic head sits at the centre of the HUD and speaks the assistant's words with real lip-sync, not a jaw flapping to a volume meter, but actual mouth shapes: lips closing on *m*, *b*, *p*, spreading on *i*, rounding on *u*. Brows ride the sentence, the eyes flick between fixation points, and it blinks. Turn the sound down and you can follow roughly what it just said.

The face ships as zero extra dependencies and one 25 KB asset. It is real measured human geometry; everything else, the skull, the rig, the lighting, is generated at startup and drawn in software, so it looks identical on a gaming rig and an old laptop, with no GPU driver in the loop.

The face is also the fastest status indicator in the app: it looks away while thinking, meets your eyes while listening, and lets its lids fall while asleep.

Underneath, AANVYA knows itself: what it is, what machine it runs on, what it can do and what it cannot do, all assembled from the live system at session start rather than written into a prompt that goes stale.

---

## 🚀 Capabilities

| Feature | Description |
|---|---|
| 🧑‍🎤 Holographic Avatar | An animated human head in the HUD, real facial geometry, lit and drawn in software, no GPU or extra packages |
| 👄 Real Lip-Sync | ~50 mouth shapes a second from the audio's formants and the transcript, closures, spreads and rounds, not a volume meter |
| 🌍 Language-Free Mouth | Articulation derived by Unicode reduction, so Latin, Cyrillic and Greek scripts all work from one rule set |
| 🙂 Facial Acting | Brows track the phrase, gaze saccades between fixations, natural blinking, a small nod on stressed syllables |
| 😐 Face as Status | Looks away while thinking, meets your eyes while listening, lids fall while asleep |
| 🎚️ Push-to-Talk | Hold Ctrl+Space and the mic opens, closed the rest of the time |
| 🔇 Self-Echo Guard | Never answers its own last sentence: the tail of its own voice is recognised and dropped without muting you |
| 🪪 Runtime Self-Knowledge | Name, OS, abilities and limits generated from the live system each session |
| 🎙️ Wake Word | Local "Hey Jarvis" detection, sleeps until called, auto-sleeps after 2 min of silence |
| ⚡ Instant Acknowledgment | A short, context-aware reply in your language the instant a longer task starts |
| 🧩 Self-Describing Skills | Actions and plugins share one shape (TOOL / PLUGIN dict + run()), auto-discovered at launch |
| 🧠 Recallable Memory | No size limit, nothing silently forgotten, the rest is looked up on demand from a local search |
| ↩️ Undo | Take back what the assistant did, files it moved, renamed, created or wrote, and settings it changed |
| ⚠️ Real Confirmation | Shutdown, restart and WiFi wait for a button you press, the model cannot confirm its own irreversible actions |
| 🎧 Audio Device Picker | Choose microphone and speakers by name, measured, so every entry actually works |
| 🔗 Session Continuity | A dropped connection, voice change or device change no longer wipes the conversation |
| 🗣️ Real-time Voice | Ultra-low latency conversation in any language via the Gemini Live API |
| 🎨 Live Theming | Recolour the entire HUD from a hue wheel or hex, the avatar retints with it |
| 🎙️ Voice Picker | Choose from 5 native Gemini voices and switch live from the UI |
| 🖥️ System Control | Launch apps, adjust volume and brightness, WiFi, shortcuts, power, all by voice |
| 👁️ Visual Awareness | Screen capture and webcam vision piped into the main session, labelled by source |
| 🌅 Morning Briefing | On first boot: greets you, reads the time, recaps yesterday, fetches live news |
| 🔔 Proactive Check-ins | Time-aware and context-aware, knows the time of day and your projects |
| 📊 Hardware Monitoring | Continuous CPU, RAM, GPU and temperature telemetry with voice alerts |
| 🔍 Multi-Mode Web Search | news / research / price / compare / search, Gemini grounded first, DDG fallback |
| ⏰ Smart Reminders | OS-native scheduled notifications (Task Scheduler / LaunchAgent / systemd) |
| 📂 File Processor | Read, summarise and answer questions about local files |
| 💻 Code Helper | Inline code review, debugging and generation |
| 🌐 Browser Control | Open URLs, navigate tabs and interact with the browser by voice |
| 📱 Remote Dashboard | Control the assistant from your phone via QR code pairing |
| 📋 Clipboard Intelligence | Copy any text and get a floating panel with Translate / Summarise / Explain / Fix |
| 🪪 Assistant Customization | Change the assistant's name, your name, voice and colour from the UI, effective immediately |

---

## ⚡ Quick Start

```bash
git clone https://github.com/rishikhetan00-ops/AANVYA-2.0.git
cd AANVYA-2.0
python setup.py        # installs deps for YOUR OS + the browser automation engine
python main.py
```

`setup.py` only installs what your operating system needs, the Windows-only libraries are skipped automatically on macOS and Linux, and vice-versa. It also checks your Python version up front. Prefer to do it by hand? `pip install -r requirements.txt` works too.

> ⚠️ **Installation Note:** If you hit a `ModuleNotFoundError` for an OS-specific package, install it with `pip install <module_name>`. The optional wake word engine is not installed here, grab it in one click from ⚙ → WAKE WORD inside the app.

---

## 📋 Requirements

| Requirement | Details |
| --- | --- |
| **OS** | Windows 10/11, macOS, or Linux |
| **Python** | 3.11, 3.12 or 3.13 |
| **Microphone** | Required for voice interaction (and for the wake word) |
| **Speakers** | Required for voice replies |
| **API Key** | Free Gemini API key (entered on first launch → `config/api_keys.json`) |
| **GPU** | Not required. The avatar is rendered in software |
| **Wake word** *(optional)* | One-click download from ⚙ → WAKE WORD (`openwakeword`, a few MB, fully local) |

---

## 🗂️ Project Structure

```
AANVYA-2.0/
├── main.py                   # Core loop — Gemini Live session, audio I/O, viseme extraction, tool dispatch
├── ui.py                     # PyQt6 HUD — avatar canvas, waveform, log panel, settings drawer, camera feed
├── setup.py                  # OS-aware installer (skips wrong-OS dependencies, checks your Python)
├── plugins/                  # Drop-in skills, each self-describes via a PLUGIN dict + run()
├── actions/                  # Bundled skills, each self-describes via a TOOL dict + handler
├── core/                     # STT, TTS, LLM client, avatar mesh, viseme engine
├── memory/                   # Long-term memory store and configuration manager
├── dashboard/                # Phone remote dashboard (QR pairing)
└── config/                   # API keys and assistant configuration
```

---

## 🙏 Third-Party Assets

| Asset | Source | Licence |
| --- | --- | --- |
| `core/face_model.obj` | [MediaPipe](https://github.com/google-ai-edge/mediapipe) canonical face model, 468 vertices of measured human face geometry | Apache License 2.0 |

---

## 🔒 Your Data

Everything stays on your machine. There is no AANVYA server, no telemetry and no account.

| What | Where | Notes |
|---|---|---|
| Gemini API key, plugin credentials | `config/api_keys.json` | Plaintext. Treat it like a password file. |
| Dashboard TLS certificate + private key | `config/certs/` | Generated locally, self-signed, never leaves the machine. |
| What the assistant remembers about you | `memory/long_term.json` | Delete the file to make it forget everything. |

All three are listed in `.gitignore`. If you have already committed `config/api_keys.json` anywhere public, revoke that key at [aistudio.google.com](https://aistudio.google.com/app/apikey) and generate a new one.

Your voice is streamed to Google's Gemini Live API while a session is open; that is the one thing that leaves your computer, and it stops when you mute or close the app.

---

## ⚠️ License and Attribution

Personal and non-commercial use only.
Licensed under **[Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**. See the `LICENSE` file.

AANVYA 2.0 is adapted from **Mark LIV** by **FatihMakes**, used under the same CC BY-NC 4.0 licence.

---

## 👤 Connect

**Rishi Khetan**

| Platform | Link |
| --- | --- |
| LinkedIn | [linkedin.com/in/rishi-khetan-648353270](https://www.linkedin.com/in/rishi-khetan-648353270/) |
| GitHub | [github.com/rishikhetan00-ops](https://github.com/rishikhetan00-ops) |
