# SK Tools

A unified, privacy-first browser toolbox by [Shalom Karr](https://shalomkarr.pages.dev/).

All processing happens **in the browser** — files never leave the page. No server, no upload, no account.

## Tools

| Tool | Page | What it does |
|---|---|---|
| 📄 Visual PDF Editor | [`/pdf.html`](pdf.html) | Merge, reorder, rotate, stamp, sign, encrypt PDFs |
| 🎬 Video Converter | [`/converter.html`](converter.html) | Batch-convert WMV / AVI / MOV / MKV → MP4 / WebM via ffmpeg.wasm |
| 🎵 Audio Toolkit | [`/audio.html`](audio.html) | Bulk-edit ID3 tags + transcode MP3 / M4A / WAV / FLAC / OGG / OPUS |
| 🖼️ Image Tools | [`/image.html`](image.html) | Resize, compress, convert PNG / JPG / WebP — batch-ready |
| 📇 VCF Splitter | [`/vcf.html`](vcf.html) | Split multi-contact .vcf files into individual cards |
| 🔐 Brute Force Demo | [`/brutes.html`](brutes.html) | Educational: watch a 4-digit PIN fall in under a second |
| 🧮 Calculator | [`/calculator.html`](calculator.html) | Clean four-function calc with history & keyboard input |
| 🤖 Claude Chat | [`/claude.html`](claude.html) | BYO-key chat with Anthropic's Claude — streaming, cost tracking, model picker |

## Design principles

1. **Client-side only.** Nothing is uploaded. WebAssembly does the heavy lifting (ffmpeg.wasm, pdf-lib).
2. **No build step.** Tailwind CDN + vanilla JS + ES modules from CDN. Open in a browser, it works.
3. **One design language.** All tools share `assets/sktools.css` and a sticky nav, so jumping between tools feels native.
4. **Drag, drop, done.** Every tool accepts drag-and-drop and shows clear progress.

## Stack

- **Tailwind CSS** (CDN) for layout
- **Vanilla JS** — no framework
- **WebAssembly** — `ffmpeg.wasm`, `pdf-lib`, `PDF.js`
- **Inter** font from Google Fonts
- **JSZip** for batch downloads

## Local dev

No build step. Open `index.html` in a browser, or serve the directory:

```bash
npx serve .
# or
python -m http.server 8000
```

## Deployment

Static site — drop the directory on Cloudflare Pages, Netlify, GitHub Pages, or any static host.

---

Built with care for everyday workflows. Files stay on your machine.
