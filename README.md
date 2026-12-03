# DeepExamCast

Turn dense exam chapter PDFs into synchronized, two-host conversational audio lectures with **zero API keys**, **zero `ffmpeg`**, and **zero frontend build tools**.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)
![TTS](https://img.shields.io/badge/Audio-edge--tts-0078D4)
![Frontend](https://img.shields.io/badge/UI-PDF.js%20%2B%20M3%20Expressive-F5C84C)

![DeepExamCast synchronized PDF reader and audio lecture demo](assets/demo.gif)

<details>
<summary>UI Screenshots (Dark PDF, Light PDF &amp; Script Studio)</summary>

| Dark PDF Reader (Inverted Nocturnal Mode) | Light PDF Reader (Standard Paper Mode) | Script Studio (Pacing, Language &amp; Batch Controls) |
| --- | --- | --- |
| ![Dark PDF Reader Mode](assets/ui_dark.png) | ![Light PDF Reader Mode](assets/ui_light.png) | ![Script Studio Side Sheet](assets/script_studio.png) |

</details>

---

## Why DeepExamCast?

Exam prep PDFs are long, formula-heavy, and passive to read late at night. DeepExamCast converts them into structured Professor + Student discussions (`HOST_A` / `HOST_B`) locked paragraph-by-paragraph to your PDF.

- **Zero API Cost:** Pairs your existing Gemini Web subscription (copy-paste JSON workflow) with free local `edge-tts` neural voices.
- **Multilingual Voice Support:** Supports **English**, **Hindi (Hinglish)**, and **Malayalam (Manglish)** with pronunciation-tuned script normalization for natural speech.
- **4 Exam Study Modes:**
  - **Deep Dive:** Thorough, paragraph-by-paragraph explanation covering every detail and formula.
  - **Revision:** Fast, high-yield recap focused on core takeaways and exam formulas.
  - **Viva Q&amp;A:** Rapid-fire oral-exam questions and concise answers to test active recall.
  - **ELI5:** Simple, analogy-driven explanations that build intuition from scratch.
- **Offline-Ready Sessions:** Caches uploaded PDFs, scripts, and content-addressed `.mp3` clips locally in `./sessions/<session_id>/`.

---

## How It Works (Input → Processing → Output)

![DeepExamCast system architecture](assets/architecture.svg)

1. **Input (PDF Extraction &amp; Cleaning):**
   - **PyMuPDF (`pymupdf`):** Extracts native tables as Markdown, strips diagonal/repeating watermarks, and groups text into reading-ordered chunks (`C1..CN`) with normalized bounding boxes in milliseconds.
   - **Optional Vision OCR (`LightOnOCR-3-0.8B` via `llama-server`):** Enriches scanned pages and equation/figure crops over OpenAI-compatible HTTP (`127.0.0.1:8081/v1`) and falls back seamlessly to PyMuPDF when offline.

2. **Processing (Prompting, Parsing &amp; Zero-`ffmpeg` TTS):**
   - **Typo-Tolerant Script Parser:** Builds pacing- and language-calibrated prompts for Gemini Web, then extracts, validates, and normalizes returned JSON (`HOST_A` / `HOST_B` lines + `tts_text` Indic normalization).
   - **Content-Addressed `edge-tts` + Pure-Python MP3 Duration:** Synthesizes lines concurrently with jittered retries and parses MPEG Layer III frame headers directly in Python—eliminating `ffmpeg`/`ffprobe` dependencies and avoiding re-synthesis on unchanged lines.

3. **Output (Synchronized Reader &amp; Dual-Deck Audio):**
   - **FastAPI + Atomic `SessionStore`:** Serves REST endpoints with 100 MB streaming uploads, per-session async locks, multi-step undo snapshots, and safe Windows audio GC.
   - **Zero-Build Frontend (`static/index.html` + PDF.js `4.10.38` ESM):** Renders a Material 3 Expressive nocturnal UI with pre-buffered dual-deck `<audio>` crossfading, wavy progress scrubber, Light/Sepia/Dark paper modes, and click-to-jump PDF highlights.

---

## Quick Start

### Prerequisites

- **Python:** `3.11+` (tested on `3.13.14`)
- **Browser:** Modern Chromium, Edge, or Firefox with ES module support
- **Optional:** `llama.cpp` Vulkan build if enabling local GPU Vision OCR

### 1. Clone &amp; Install Dependencies

```powershell
# Windows (PowerShell)
git clone https://github.com/acedreamer/examcast.git
cd examcast
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# macOS / Linux
git clone https://github.com/acedreamer/examcast.git
cd examcast
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Start the Server

```bash
uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

Open `http://127.0.0.1:8000` in your browser.

---

## Study Workflow &amp; Shortcuts

- **1. Upload PDF:** Click **Upload PDF** to parse chunks (`C1..CN`) and auto-select the next uncovered page batch.
- **2. Generate Script:** Open **Script Studio**, pick **Pacing** and **Language**, click **Copy Prompt for Gemini Pro**, and paste the JSON response back.
- **3. Listen &amp; Navigate:** Choose a voice pair and click **Generate Audio**. Click any amber PDF highlight to jump straight to that explanation.

**Keyboard Shortcuts:** `Space` Play/Pause · `←` / `→` Previous/Next Line · `R` Repeat Current Line · `Esc` Close Menus

---

## Optional Enhancements

### Local GPU Vision OCR (`LightOnOCR-3-0.8B`)

Run a Vulkan build of `llama-server` on port `8081` for scanned PDFs and complex math formulas (works on AMD 4 GB+ VRAM, NVIDIA, and Intel GPUs):

```powershell
# Windows (PowerShell)
huggingface-cli download mradermacher/LightOnOCR-3-0.8B-GGUF --include "*Q8_0.gguf" "mmproj*.gguf" --local-dir models
.\llama-server.exe -m models\LightOnOCR-3-0.8B-Q8_0.gguf --mmproj models\mmproj-LightOnOCR-3-0.8B-F16.gguf -ngl 99 --port 8081
```

### Offline PDF.js Assets

Saved sessions play cached audio offline automatically. To render PDFs with zero internet access, vendor PDF.js `4.10.38` into `static/vendor/`:

```powershell
New-Item -ItemType Directory -Force static\vendor | Out-Null
Invoke-WebRequest "https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.min.mjs" -OutFile "static\vendor\pdf.min.mjs"
Invoke-WebRequest "https://cdn.jsdelivr.net/npm/pdfjs-dist@4.10.38/build/pdf.worker.min.mjs" -OutFile "static\vendor\pdf.worker.min.mjs"
```

---

## Configuration &amp; Testing

- **`DEEPEXAMCAST_TTS_CONCURRENCY`:** Concurrent `edge-tts` tasks (`1`–`5`, default `4`).
- **`DEEPEXAMCAST_VISION_URL`:** Vision OCR base URL (default `http://127.0.0.1:8081/v1`).
- **`DEEPEXAMCAST_VISION_MODEL`:** Vision model identifier (default `lightonocr-3`).
- **`DEEPEXAMCAST_VISION_TIMEOUT`:** Per-page/crop timeout in seconds (default `45.0`).

Run the test suite (`pytest>=8.0`, `httpx>=0.27`):

```bash
pip install -r requirements-dev.txt
python -m pytest -v
```
