# Words Per Minute Reader

A self-contained, offline **RSVP speed reader**: paste or import text and read it one word at a time at your chosen words-per-minute pace.

## Features
- Single-word display with adjustable **WPM**, font size, font family, and colour
- Optional **red middle-letter** pivot to anchor your eye
- **Dark / light** themes
- **Import** `.txt`, `.docx`, `.pdf`, and `.epub` files (parsed entirely in the browser — nothing is uploaded)
- **Chapters**: auto-detected from EPUB/PDF/DOCX structure (or headings in pasted text), shown as a segmented progress bar with click-to-jump and ‹ › navigation
- **Bookmarks** + automatic resume where you left off
- **Library** page with covers, rename, delete, and per-book progress
- **Export / Import** backup of your whole library as JSON
- Works **fully offline** and is **installable** (PWA) — "Add to Home Screen" on mobile

## Privacy
Your texts, reading positions, and bookmarks never leave your device — they're stored in your browser (IndexedDB). The hosted version only serves the app code.

## Running locally
Open `index.html` in any modern browser. Keep it next to the `vendor/` folder.

## Keyboard shortcuts
- **Space** — play / pause
- **← / →** — previous / next word
- **[ / ]** — previous / next chapter
- **↑ / ↓** — adjust speed
