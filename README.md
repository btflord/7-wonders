# Seven tools, seven worlds

A small portfolio by [Arnab Kar](mailto:bonnykar2@gmail.com) — seven single-purpose browser tools, each dressed in a completely different design language. No build step, no backend, no sign-ups; everything runs client-side.

## The tools

| Tool | Does | Style |
|------|------|-------|
| **Unit Shift** | Convert length, weight, temperature & data | Glassmorphism |
| **Pass Forge** | Generate strong passwords | Neumorphism |
| **QR Snap** | Turn text/links into downloadable QR codes | Brutalism |
| **Palette Lens** | Pull a colour palette from any image | Claymorphism |
| **Pixel Press** | Convert & compress images (resize + quality) | Aurora |
| **Format Flip** | Convert data files: CSV · XLSX · XLS · Parquet · JSON · XML · TXT | Skeuomorphic paper |
| **Focus Timer** | Pomodoro with generative ambient soundscapes | Dark immersive |

## Run locally

It's plain static HTML/CSS/JS — just serve the folder:

```bash
python3 -m http.server 8137
# then open http://localhost:8137
```

## Dependencies

Everything is in-browser. Two tools pull a library from a CDN at runtime:

- **QR Snap** — [qrcodejs](https://github.com/davidshimjs/qrcodejs)
- **Format Flip** — [SheetJS](https://sheetjs.com) for spreadsheets, plus [hyparquet](https://github.com/hyparam/hyparquet) / hyparquet-writer for Parquet

## Deploy

Drop the folder onto GitHub Pages, Netlify, or Vercel as-is.

---

Built by Arnab Kar · 2026
