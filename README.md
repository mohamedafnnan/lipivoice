# LipiVoice — Document Text Extractor

**Live App →** [mohamedafnnan.github.io/lipivoice](https://mohamedafnnan.github.io/lipivoice/)

A client-side, bilingual (**Malayalam · English**) document text extraction and voice synthesis web application. Extract text from images and PDFs with in-browser OCR, refine the output in an editorial text workspace, listen with adjustable voice and speed controls, and export downloadable MP3 audio — all from a single self-contained `index.html` file with zero backend required.

Built by Mohamed Afnnan.

---

## Brand & Design System

LipiVoice uses an editorial, archival-paper visual system designed for long-form Malayalam and English reading comfort:

- **Surface & Ink Tokens:** Warm archival paper light mode (`#F7F5F0` canvas · `#FFFFFF` elevated cards) paired with deep charcoal dark mode (`#0E1012` canvas · `#16191D` elevated surfaces) and vermilion ink accents (`#C2410C` light · `#EA580C` dark).
- **Typography:** `Plus Jakarta Sans` for headings, `Inter` for UI controls and metadata, `Noto Sans Malayalam` for crisp Malayalam script rendering, and `tabular-nums` for live counters and audio durations.
- **Accessibility (WCAG 2.2 AA):** Visible focus rings across all interactive controls, skip-to-workspace landmark link, keyboard-accessible file dropzone, `Escape`-to-close focus return on the History drawer and Backend Integration modal, `aria-live="polite"` status announcements, and `prefers-reduced-motion` support for the audio equalizer.

---

## Privacy & Client-Side Guarantee

**100% Local Browser Processing:** Image OCR (`Tesseract.js`), PDF text extraction and rasterization (`PDF.js`), speech playback (`Web Speech API`), and MP3 encoding (`LameJS`) run entirely inside your browser. Uploaded images, PDFs, and extracted text are never transmitted to an external server, and extraction history (up to 20 recent items) is stored locally in `localStorage`.

---

## Core Features (EXTRACT · EDIT · LISTEN)

### 1. EXTRACT — Image OCR, Native PDF & Scanned PDF Fallback

- **Three Input Modes:** **Image to Text** (`PNG`, `JPG`, `WebP`), **PDF to Text** (native text layer extraction with automatic or forced scanned-PDF OCR fallback and custom page-range selection), and **Direct Text** input.
- **Multilingual OCR Engine (`Tesseract.js 5.1.1`):** Supports bilingual `mal+eng` (**ML + EN**), pure Malayalam `mal` (**മലയാളം**), and pure English `eng` (**English**) recognition with live progress reporting.
- **Pre-Processing Canvas:** Interactive image preview with **90° rotation** and a **grayscale / high-contrast boost** toggle to improve OCR accuracy on low-contrast scans and photos.

### 2. EDIT — Bilingual Text Workspace & History

- **Live Telemetry:** Real-time word count, character count, estimated spoken audio duration, and a visual **Malayalam vs. English script composition bar**.
- **Cleanup & Formatting Tools:** Built-in **Find & Replace**, one-click **OCR whitespace/artifact cleanup**, adjustable reading font size (`A-` / `A+`), clipboard copy (with fallback), `.TXT` export, and instant clear.
- **Local History Drawer:** Automatically saves up to 20 recent extractions in `localStorage` with quick search, reload, and individual or bulk delete.

### 3. LISTEN & EXPORT — Text-to-Voice & MP3 Studio

- **Voice Playback (`Web Speech API`):** Curated Malayalam and English presets alongside dynamically detected OS/browser voices, with Play, Pause, Resume, Stop, and an animated equalizer.
- **Fine-Grained Controls:** Speaking speed slider from `-50%` to `+100%` (`0.5x`–`2.0x`) with quick presets (`0.75x` · `1.0x` · `1.25x` · `1.5x`) and pitch control (`0.7x`–`1.3x`).
- **Client-Side MP3 Export (`LameJS 1.2.1`):** Encodes downloadable **128 kbps MP3** audio directly in the browser (with automatic WAV fallback) and provides an inline `<audio controls>` player.
- **Optional Neural TTS Backend:** Includes an in-app integration modal with a ready-to-run **FastAPI + `edge-tts`** snippet (`ml-IN-SobhanaNeural` and `ml-IN-MidhunNeural`) for teams that want server-side neural Malayalam MP3 synthesis in production.

---

## Architecture & Tech Stack

LipiVoice is intentionally packaged as a single, zero-build-step `index.html` file so it can be opened locally, hosted on GitHub Pages, or embedded anywhere without a bundler:

| Layer | Library / API | Version |
| :--- | :--- | :--- |
| Styling & Layout | Tailwind CSS (CDN) + Custom CSS Tokens | `3.4.17` |
| Iconography | Lucide Icons | `0.460.0` |
| Optical Character Recognition | Tesseract.js (`mal+eng`, `mal`, `eng`) | `5.1.1` |
| PDF Parsing & Rasterization | PDF.js | `3.11.174` |
| Audio Playback | Browser Web Speech API (`speechSynthesis`) | Native |
| MP3 Encoding | LameJS (128 kbps client-side encoder) | `1.2.1` |

---

## Run Locally & Deploy

### Local Preview

No build step or package installation is required. Clone the repository and serve `index.html` over any local static server (recommended over `file://` so Web Workers for Tesseract.js and PDF.js load cleanly):

```bash
git clone https://github.com/mohamedafnnan/lipivoice.git
cd lipivoice
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### GitHub Pages Deployment

1. Push `index.html` and `README.md` to the `main` branch.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

---

## Platform Notes & Known Constraints

- **System Voice Availability:** Browser `speechSynthesis` voices depend on the user's OS and browser language packs. If a native Malayalam voice is not installed locally, the app falls back cleanly to available voices and includes the `edge-tts` FastAPI snippet inside the **Backend API** modal for neural Malayalam MP3 generation.
- **First-Run OCR Model Download:** The first time you run Malayalam or English OCR, Tesseract.js fetches the `.traineddata` language model in the browser and caches it in IndexedDB for subsequent runs.
