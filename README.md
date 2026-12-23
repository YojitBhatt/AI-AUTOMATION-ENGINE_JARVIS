# Jerry — Jarvis-Style Voice & Computer-Use Agent

Jerry is a Python-based voice and desktop automation assistant powered by the **Google Gemini API** (`google-genai` Interactions API, `gemini-3.8-flash`), **SpeechRecognition + sounddevice** for microphone input, **pyttsx3** for instant offline text-to-speech, and **PyAutoGUI / MSS / psutil** for full laptop control.

## Features

- **Voice-Activated ("Hey Jerry") + Siri-Style Follow-Ups**: Listens continuously for wake words (`jerry`, `hey jerry`, `ok jerry`), speaks replies aloud, and stays listening briefly for follow-up commands without repeating the wake word.
- **Open Any App**: Launches built-in Windows apps, `PATH` executables, Start Menu `.lnk` shortcuts, and Microsoft Store / Start Apps (`Claude`, `Antigravity`, `Spotify`, etc.) with space-tolerant matching.
- **Play Any Song & Media Controls**: Plays songs on YouTube (auto-resolving the top video) or Spotify, plus play/pause, next, previous, and volume controls.
- **Read & Reply to Emails**: Reads recent/unread emails via IMAP and sends replies via SMTP (with confirmation), or opens a `mailto:` draft in your default mail app.
- **Screen Vision (`inspect_screen`)**: Captures your monitor and uses Gemini multimodal vision to locate buttons, text fields, or UI elements by `(x, y)` coordinates.
- **Mouse & Keyboard Automation**: Click, scroll, type, press media/volume keys, and trigger hotkeys (`ctrl+c`, `alt+tab`, `win+d`).
- **OS & File Automation**: Run PowerShell commands, read/write files, manage the clipboard, and check CPU/RAM/battery.
- **Safety Guardrails**: Prompts for confirmation before running PowerShell commands, writing files, or sending emails (configurable via `.env` or `--yes`).
- **Text & One-Shot Modes**: Run interactively in the terminal (`--text`) or execute a single command (`--once "..."`).

## Setup

1. Create and activate the virtual environment (already created in `.venv` if you used the setup):

   ```powershell
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and add your Gemini API key:

   ```powershell
   Copy-Item .env.example .env
   ```

   Edit `.env` and set `GEMINI_API_KEY=...` (get a key from [Google AI Studio](https://aistudio.google.com/apikey)).

## Usage

### Voice Mode (Default)

```powershell
python -m jerry
```

Say **"Hey Jerry, open Notepad and write hello world"** or **"Jerry, what's my battery and CPU usage?"**

### Interactive Text Mode

```powershell
python -m jerry --text
```

### Single Command Mode

```powershell
python -m jerry --once "Open calculator" --no-tts
```

## Running Tests

```powershell
pytest
```
