---
name: Bug report
about: Report a bug in PDF parsing, TTS synthesis, script parsing, or the reader UI
title: "[Bug]: "
labels: bug
---

## What happened?
A clear description of the bug.

## Area affected
- [ ] PDF parsing (`pdf_parser.py` / `vision_ocr.py`)
- [ ] Prompt generation or Gemini JSON parsing (`prompt_builder.py` / `script_parser.py`)
- [ ] Audio synthesis (`tts_engine.py` / `edge-tts`)
- [ ] Reader UI & PDF sync (`static/index.html` / PDF.js)
- [ ] Session management / API (`app.py` / `session_store.py`)

## Steps to reproduce
1. Upload PDF / select pacing & language:
2. Action taken:
3. Error or unexpected behavior observed:

## Environment
- OS: (e.g., Windows 11, Ubuntu 24.04, macOS)
- Python version: (e.g., 3.13)
- Browser: (e.g., Chrome, Edge, Firefox)
- Vision OCR enabled?: Yes / No
- Language & Pacing mode: (e.g., English / Deep Dive, Hindi / Revision, Malayalam / ELI5)

## Logs or screenshots
Paste any relevant `uvicorn` terminal traceback or browser console errors here.
