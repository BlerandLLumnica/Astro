# Astro — Voice Assistant (Jarvis-like)

This repository contains a minimal voice-activated assistant named Astro.

Components:
- `backend/main.py` — Flask API proxy to OpenAI (requires `OPENAI_API_KEY`)
- `frontend/index.html`, `app.js`, `style.css` — browser UI using Web Speech API for recognition and synthesis

Prerequisites:

- Node.js installed
- Python installed for the Flask backend, or Ollama installed if you want local LLM support
- A working `OPENAI_API_KEY` in `.env` if you do not have Ollama installed

Setup (Windows):

1. Install backend dependencies:

```powershell
cd c:\Users\famil\OneDrive\Desktop\Astra
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

If `python` is not found, install Python from https://python.org and then retry. You can also use `py -3` if available.

2. Copy `.env.example` to `.env` and set your API key:

```powershell
copy .env.example .env
```

Then edit `.env` and add your `OPENAI_API_KEY`.

3. Run the backend:

```powershell
cd c:\Users\famil\OneDrive\Desktop\Astra\backend
python main.py
```

If you do not have Python, install Ollama separately and the app can use it if `OPENAI_API_KEY` is absent.

4. Run Astro as a desktop app:

```powershell
cd c:\Users\famil\OneDrive\Desktop\Astra
npm install
npm start
```

This will open Astro in a desktop window using Electron.

If Electron reports an install issue, run:

```powershell
npm uninstall electron
npm install electron@latest --save-dev
npm start
```

Troubleshooting:

- If the backend is not running, Astro cannot send AI requests.
- If the desktop app launches but the microphone request does not appear, make sure Windows allows microphone access.
- If speech recognition is unavailable in Electron, use the typed command box in the app UI.

Notes:
- The desktop app loads the frontend from local files, so it does not require a browser page.
- The app will try the backend; if unreachable it will notify you.
- Supported commands include `open folder`, `open file`, `create file`, and natural command text entered in the command box.
