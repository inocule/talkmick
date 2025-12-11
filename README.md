# TalkingMick — Local & Azure LLM Mascot

This repository contains two separate Mick mascot implementations:

- `talkingMick/` — Azure OpenAI (cloud) version (Azure deployment + frontend)
- `talkingMick_claudio/` — Local LLM version (GGUF / FAISS RAG + Kokoro TTS)

This README gives quick setup and run steps for both flavors. Keep the folders separate.

**Prerequisites**

- Python 3.9+ and `venv` (Windows PowerShell used in examples)
- A virtual environment located at the repository root is recommended: `D:\Programming\talkingMick\venv`
- A modern browser (Chrome/Edge) for Web Speech API support

Quick general steps (PowerShell)

```powershell
# from repository root
cd D:\Programming\talkingMick
# Activate venv (adjust path if different)
& .\venv\Scripts\Activate.ps1
```

---
**Azure version — `talkingMick/`**

1. Install dependencies

```powershell
cd D:\Programming\talkingMick\talkingMick
pip install -r requirements.txt
```

2. Add environment variables

Create a `.env` in `talkingMick/` (or set system env vars):

```dotenv
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_API_VERSION=2024-02-01
AZURE_OPENAI_DEPLOYMENT=your-deployment-name
```

Use the appropriate API version and deployment for your Azure resource. The server reads `.env`.

3. Start the LLM server

```powershell
python llm_server.py
```

4. Start TTS (if applicable) and serve frontend

- If you use the bundled Kokoro TTS server, run its script (if present). Otherwise browser TTS fallback is used.
- Serve the frontend folder or open `index.html` in a browser. To serve on a simple HTTP server:

```powershell
# from talkingMick folder (or whichever folder contains index.html)
python -m http.server 8001
# then open http://localhost:8001 in browser
```

Troubleshooting

- If the Azure client fails to initialize, verify `.env` values (endpoint, key, deployment) and OpenAI package compatibility.
- Check server logs for errors and network/firewall issues.

---
**Local version — `talkingMick_claudio/`**

This folder is intended for running a local GGUF model with optional FAISS RAG and Kokoro TTS.

1. Install dependencies

```powershell
cd D:\Programming\talkingMick\talkingMick_claudio
pip install -r requirements.txt
```

2. Place model & assets

- Put your GGUF model files (e.g. `Phi-4-mini-instruct-Q4_K_M.gguf`) and `knowledge.json` in the folder.
- Kokoro TTS model files (if used) should be alongside `tts_server.py` (e.g., `kokoro-v1.0.onnx`).

3. Start the local LLM server

```powershell
python slm-server.py
```

4. Start the TTS server (if available)

```powershell
python tts_server.py
```

5. Serve the frontend or open `index.html` directly

```powershell
python -m http.server 8000
# open http://localhost:8000
```

Notes

- The local server may require additional packages like `faiss-cpu` and `sentence-transformers` for RAG. These can be large and take time to install.
- If you only need CPU inference, avoid `onnxruntime-gpu` or other GPU-only packages.

---
**Common commands**

Backup installed packages:

```powershell
pip freeze > pkgs-before.txt
```

Reinstall from backup:

```powershell
pip install -r pkgs-before.txt
```

Uninstall example (be careful):

```powershell
pip uninstall -y <package-name>
```

---
**Where to look**

- `talkingMick/llm_server.py` — Azure-backed server
- `talkingMick_claudio/slm-server.py` — Local GGUF server
- `talkingMick_claudio/tts_server.py` — Kokoro TTS server (if present)
- `index.html` / `app.js` in each folder — frontend

If you'd like, I can:
- Generate a condensed `requirements-azure.txt` and `requirements-local.txt`
- Add start scripts (`run-azure.ps1`, `run-local.ps1`)
- Help remove unneeded packages from your venv safely (I'll create a checklist and uninstall commands)

---
License: MIT (adjust as desired)
