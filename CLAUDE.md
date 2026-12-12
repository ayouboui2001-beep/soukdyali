# CLAUDE.md — SoukDyali

Landing page for SoukDyali, a digital sheep market (الحوالة) for Eid al-Adha in Morocco: buy the sheep directly from the breeder (الكساب) at a fair price, without middlemen.

## Talking to me
- Reply in Moroccan Darija.
- Page content is in Arabic / Darija, right-to-left (`dir="rtl"`).

## What's here
- One self-contained file: `soukdyali (1).html` — HTML, CSS (in `<style>`) and JS (in `<script>`) together. No build step, no package manager.
- Fonts from Google Fonts: Cairo (body) and Archivo Black (logo/headings).
- Design tokens are CSS variables in `:root` (greens `--green-deep #0F5132`, `--green-mid`, `--green-bright`, grays, shadows, radii). Reuse them instead of new hard-coded colors.

## How to work on it
- Open the file directly in a browser to preview. Check both mobile and desktop widths.
- Keep everything in the single file unless I ask to split it.
- Keep RTL layout correct (use logical properties like `margin-inline-start` when adding styles).
- Small, focused edits; follow the existing section comments (`/* ─── NAV ─── */` style).
- Ask before renaming the file (the name has a space and parentheses, so quote it in shell commands).
