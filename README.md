# NovaAI

![Downloads](https://img.shields.io/github/downloads/rahulmahasetha/NovaAI/total?style=for-the-badge&color=2563eb&label=Downloads)
![Release](https://img.shields.io/github/v/release/rahulmahasetha/NovaAI?style=for-the-badge&color=10b981&label=Latest%20Version)
![Platform](https://img.shields.io/badge/Platform-macOS%20(Universal)-0f172a?style=for-the-badge)

**NovaAI** is a fast, private, AI-powered interview & technical problem-solving copilot for macOS.

---

## Download

- **[Download NovaAI.dmg (v1.0.0)](https://github.com/rahulmahasetha/NovaAI/releases/latest/download/NovaAI.dmg)**

---

## How to Install on macOS

1. **Download** `NovaAI.dmg` from the link above.
2. **Open** `NovaAI.dmg` and drag **NovaAI.app** into your **Applications** folder.
3. **Clear macOS quarantine** (only needed once if macOS says the app cannot be verified):
   Open **Terminal** and run:
   ```bash
   xattr -cr /Applications/NovaAI.app
   ```
4. **Launch NovaAI** from Applications or Spotlight (`Cmd + Space` → `NovaAI`).
5. **Grant Permissions** when prompted once:
   - **Microphone** (for voice input & live interview listening)
   - **Screen Recording** (for `Cmd + Shift + S` instant screen capture & solve)

---

## First-Time Setup (5-Step Wizard)

1. **Welcome** — Click **Start Setup**.
2. **Configure AI Providers** — Enter **Groq API Key A** and **Groq API Key B** (required for automatic failover and sub-second responses). Key C and Google Gemini are optional.
   - Get free Groq keys at [console.groq.com](https://console.groq.com).
3. **Voice Transcription** — Select **Local Whisper (Offline)** so all speech stays private on your Mac.
4. **Local Whisper Engine** — NovaAI automatically creates an isolated Python virtual environment and installs Whisper locally.
5. **Speech Model Setup** — Click **Download Turbo Model** so offline transcription is ready immediately.

Once setup finishes, NovaAI runs quietly in the background without cluttering your Dock.

---

## How to Use NovaAI

### Keyboard Shortcuts
| Shortcut | Action |
|---|---|
| `Cmd + Shift + V` | Show / hide NovaAI assistant windows on any screen or fullscreen app |
| `Cmd + Shift + C` | Open / hide the Chat window on your current screen |
| `Cmd + Shift + S` | Silently capture your screen and stream the answer |
| `Alt + R` | Start / stop voice listening |
| `Cmd + ,` | Open Settings |
| `Cmd + Opt + Shift + Q` | Quit NovaAI |

### Chat, Code & Context
- **Ask anything:** Type a coding problem, system design question, or single tech term (e.g. `react`, `jwt`, `docker`), or paste a screenshot directly into the chat box.
- **Line-by-line code explanations:** Code answers include the full code first, followed by a line-by-line breakdown, approach, complexity, edge cases, and optimization notes.
- **Copy individual messages:** Every message has its own **Copy** button at the bottom.
- **Attach context (`+` button):** Click the `+` icon in the chat box to view stored counts and add:
  - **Notes** (or type `remember ...` / `delete my ...`)
  - **Job Description** (tailors answers to the target role)
  - **Resume** (PDF, DOCX, or TXT)
  - **Project Codebase** (indexes your project folder for fast codebase Q&A)

### Voice Modes
- **Hold Mic:** Hold the mic button to record continuously until you release.
- **Auto Answer:** Automatically listens and answers interviewer questions in real time.
- **Glance / Deep:** Switch between concise spoken bullets (**Glance**) and full detailed explanations (**Deep**).

### Automatic Software Updates
- Open **Settings (`Cmd + ,`) → About & Updates** and click **Check for Updates**.
- Whenever a new version is released, click **Update & Restart** to download, install, and relaunch automatically.

---

## Next Version Coming Soon

> **v1.1.0 & beyond — Coming Soon!**
> More performance improvements, expanded voice & UI refinements, and new productivity features are on the way. Stay tuned and use **Settings → Check for Updates** to get new releases automatically.

---

Developed by **Rahul Mahaseth** · All rights reserved.
