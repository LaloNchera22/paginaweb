# mnnsor — landing

English-language landing page for **mnnsor**, an autonomous red-team lab for LLMs.

## Stack
- Single static `index.html`
- Google Fonts: Sora (display + wordmark), Inter (body), JetBrains Mono (metadata)
- No build step — open the file or serve the directory.

## Local preview
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Structure
- Hero with a live, simulated red-team terminal panel
- Adapters strip
- Problem grid (3 vectors)
- Product cards: `mnnsor / Kit` (open source) and `mnnsor / Continuous` (enterprise)
- Manifesto pullquote
- Why mnnsor (4-up grid)
- 14-day process timeline
- Final CTA + footer
