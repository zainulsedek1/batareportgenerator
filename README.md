# Bata Report Generator

A single-file, browser-based tool that turns a screenshot of the daily sales tracking sheet into a branded, shareable performance report — no server, no install, no API key.

Built for the 2PM / 6PM / 10PM daily sales update cycle.

## Features

- **Dashboard** — a compact, plain-language snapshot: shortfall, commitment %, YoY comparison, NFT%, and a rule-based summary that flags which branches need attention and why.
- **Screenshot → data** — drop in a screenshot of the tracking sheet; OCR (running entirely in your browser) reads the numbers automatically.
- **Editable review step** — every extracted number is editable before anything is shared. If OCR can't confidently match a row to the expected columns, that row is left blank and flagged rather than risk silently shifting numbers into the wrong column.
- **Branded report export** — a full landscape report card (region + district tables, KPI summary, performance insights, promotion breakdown) exportable as PNG or PDF, ready to post to WhatsApp.
- **Rule-based performance insights** — tiers every branch (critical / watching / on track / ahead), flags which single branch contributes most to the total shortfall, distinguishes a genuine YoY decline from a branch simply given a stretch target, and checkpoint-aware phrasing (2PM/6PM/10PM read differently).

## How it works

1. **Dashboard** (top) — updates live as data changes.
2. **Attach a screenshot** — upload, then run OCR.
3. **Review & fix the data** — every cell is a plain editable field.
4. **Generate report** — download the branded PNG or PDF.

## Getting started

### Option A — GitHub Pages (recommended)

1. Push `index.html` to a repo (root of the `main` branch is simplest).
2. In the repo, go to **Settings → Pages** → set Source to the `main` branch, `/ (root)`.
3. Your tool is live at `https://<your-username>.github.io/<repo-name>/`.

No build step — it's a single static HTML file.

### Option B — Run it locally

Double-click `index.html`, or open it in Chrome/Edge/Firefox directly. No server needed.

> Both options need an internet connection the *first* time OCR or export is used in a given browser, since the OCR engine, PNG/PDF export libraries, and fonts load from a CDN (~10–15MB total, cached by the browser after that). Once cached, most of the tool keeps working offline.

## Why the summary is rule-based, not AI-generated

The performance summary and per-branch insights are produced by a deterministic JavaScript rule engine, not a live call to an LLM. This is a deliberate tradeoff:

- **No API key exposure.** A statically hosted page (like GitHub Pages) has no server-side code — any API key embedded in the page's JavaScript is visible to anyone who opens dev tools, regardless of whether the source repo is private. Adding a *real* AI-generated summary would need a small secured backend (e.g. a Cloudflare Worker or Vercel/Netlify function) to hold the key server-side and proxy the request. That's a reasonable next step if you want richer prose, but it moves the tool away from "single portable file, zero cost, works offline."
- **Zero cost, zero dependency.** The current approach never fails due to an API outage, rate limit, or billing issue, and costs nothing to run at any scale.

The rule engine still does real analysis, not just number restating: it tiers every branch, flags which single branch is driving most of the shortfall, distinguishes an ambitious target from an actual sales decline (by comparing this year's target against last year's actual), and adjusts phrasing based on which checkpoint (2PM/6PM/10PM) it's being generated for.

## Technical details

| Piece | Library | Notes |
|---|---|---|
| OCR | [Tesseract.js](https://github.com/naptha/tesseract.js) | Runs client-side; image is upscaled + contrast-enhanced before OCR for better accuracy |
| PNG/PDF export | [html2canvas](https://github.com/niklasstoerum/html2canvas) + [jsPDF](https://github.com/parallax/jsPDF) | The exported report card uses a deliberately flat, simple design (no blur/glow) for reliable rendering — the glassmorphism styling is confined to the app UI around it |
| Fonts | Google Fonts (Archivo Black, Inter) | |

All data entry, OCR processing, and report generation happen **entirely in the browser** — nothing is uploaded to any server, including the screenshot itself.

## Known limitations

- **OCR accuracy depends on image quality.** A clean digital screenshot (Snipping Tool, Cmd+Shift+4) works far better than a photo of a screen — glare, angle, and moiré patterns from a phone camera are a fundamental OCR problem, not something this tool can fully work around. If OCR returns very little text, it says so rather than silently producing a mostly-empty table.
- **Remarks aren't auto-read.** They sit in a column visually separate from the numeric grid that OCR can't reliably line up — enter these manually.
- **Modern browser required** for the glassmorphism UI (`backdrop-filter` support: recent Chrome, Edge, Firefox, or Safari). The exported report itself doesn't depend on this.
- Tested in Chromium-based browsers; not verified elsewhere.

## Customizing

- **Columns**: the `COLUMNS` array near the top of the script defines every metric column (key, label, abbreviation, whether it's a percentage or signed value). Add/remove/reorder here to match a different sheet layout.
- **Insight thresholds**: the tier bands (critical/watching/on track/ahead), the YoY-decline cutoff, and the "stretch target" growth threshold are plain constants inside `computeInsights()` — adjust to match your own internal benchmarks.
- **Sample data**: the `SAMPLE` object is a full example week, useful for testing the export pipeline without needing OCR to succeed first.

## Note on branding

This tool embeds the Bata logo and follows an internal Bata report format. It's intended for internal team use, not public redistribution.
