# Fetal Medicine: A Radiologist's Companion — Motion Comic Library

A fast, deduplicated, volume-wise static GitHub Pages library for the **Fetal Medicine: A Radiologist's Companion** interactive motion comic series (**8 volumes · 110 panels · 59 unique plates**).

**Live Site:** https://medicoforever.github.io/fetal-medicine-motion-comic/

## Complete Source Textbook (PDF)

- **[View / Download Extended Edition PDF (87 pages · 4.43 MB · 112 bookmarks · 109 links)](https://medicoforever.github.io/fetal-medicine-motion-comic/assets/docs/Fetal_Medicine_Radiologist_Companion_Extended_Edition.pdf)**
- Covers the **Prologue**, **Chapters 1–16** (Core Parts I–VII, pp. 1–80), **Appendix** (30 cloud textbooks + 9 video masterclasses + 10 portals), and **Chapters 17–22** (Extended Parts VIII–X, pp. 81–87).
- **Parity audit vs Volumes 1–8:** All 60/60 clinical vignettes, 236/236 distinct quantitative cutoffs, and 49/49 unique URLs from the PDF are present across Volumes 1–8.


## Student Quick-Start Sheet

- **[Open Beginner Quick-Start →](https://medicoforever.github.io/fetal-medicine-motion-comic/quick-start/)** — 3-pass reading guide, Top 15 everyday numbers, interactive 20-plane anomaly scan checklist (`localStorage`), and 4 copy-paste PCPNDT-neutral normal report templates.

## Volumes

| Volume | Edition | Title & Direct Link | Panels | Plates | Page HTML Size |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Vol 1** | Core Series | [The Rising Sea, First Trimester, Brain, Face & Heart](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-01/) | 22 | 12 | `77.4 KB` (was `6.86 MB`) |
| **Vol 2** | Core Series | [GI Tract, Kidneys, Skeleton & Endemic Syndromes](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-02/) | 15 | 9 | `61.9 KB` (was `5.17 MB`) |
| **Vol 3** | Core Series | [Growth, Dopplers, Twins & Placenta Accreta](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-03/) | 14 | 8 | `63.7 KB` (was `5.18 MB`) |
| **Vol 4** | Core Series | [Genetics, Surveillance, Indian Law & Therapeutics](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-04/) | 16 | 9 | `70.3 KB` (was `5.64 MB`) |
| **Vol 5** | Core Series | [Nomogram Atlas, All 60 Vignettes & Cloud Library](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-05/) | 23 | 10 | `155.9 KB` (was `6.27 MB`) |
| **Vol 6** | Extended Edition | [Fetal MRI Mastery & Hydrops / IUT](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-06/) | 7 | 4 | `36.5 KB` (was `2.54 MB`) |
| **Vol 7** | Extended Edition | [Fetal Arrhythmias & Fetal Tumors / EXIT](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-07/) | 7 | 4 | `35.5 KB` (was `2.88 MB`) |
| **Vol 8** | Extended Edition | [Fetal Interventions, 3D/4D Mastery & ALARA Safety](https://medicoforever.github.io/fetal-medicine-motion-comic/volumes/vol-08/) | 6 | 3 | `34.7 KB` (was `2.07 MB`) |

## Folder Structure

```text
.
├── index.html                  # Lightweight Series Library Hub (search & edition filters)
├── quick-start/index.html      # Top 15 numbers, 20-plane checklist & 4 report templates
├── .nojekyll                   # Bypass Jekyll processing on GitHub Pages
├── README.md
├── assets/
│   ├── docs/
│   │   └── Fetal_Medicine_Radiologist_Companion_Extended_Edition.pdf
│   ├── audio/
│   │   └── bg-music.mp3        # Single deduplicated background track (cached across all volumes, lazy-loaded)
│   └── images/
│       └── vol-01/ … vol-08/   # 59 unique extracted JPEG plates (zero duplication)
└── volumes/
    └── vol-01/ … vol-08/       # Standalone fast-loading HTML volume pages with Library & Prev/Next nav
```

## Optimizations Applied

- **Removed exact duplicate file:** `Fetal Medicine Companion — Vol 7_ Arrhythmias & Fetal Tumors_EXIT (1).html` (byte-identical SHA-256 duplicate of Vol 7).
- **Deduplicated audio:** Extracted the identical `430.4 KB` MP3 repeated inside all 8 volumes into one shared `assets/audio/bg-music.mp3` with `preload="none"`.
- **Extracted inline base64 images:** Converted all 59 base64-embedded JPEG plates into clean static files (`23.7 MB` total raw JPEGs, avoiding ~33% base64 bloat) for faster parsing and browser caching.
- **Volume-wise static pages:** Split into a lightweight `index.html` hub + 8 standalone volume pages (`35–156 KB` HTML each) with seamless **All Volumes** and **Prev / Next Volume** navigation.
- **Fixed template placeholders:** Cleaned up un-interpolated `{len(PANELS)}` and mislabeled `Volume 2` drawer headings in Volumes 6–8.
