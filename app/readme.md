# Sprint Start Trainer (PWA)

Training app for athletics sprint starts: the full "On your marks" → "Set" → gun sequence,
with adjustable blue (marks→set, 1–20 s) and green (set→gun, 0.5–2.5 s) intervals, optional
gun-timing variance (± %), voice cues (built-in speech synthesis or optional `on_your_marks.mp3`
/ `set.mp3` files dropped in this folder), and a rep counter persisted in `localStorage`.

## Structure

| File | Role |
|---|---|
| `index.html` | Whole app (HTML + CSS + JS, self-contained) |
| `manifest.json` | PWA manifest (standalone display, icons) |
| `sw.js` | Service worker — offline cache, bump `CACHE` version on any asset change |
| `gunshot.mp3` | Starting-gun sound |
| `sprinter_step_1/2/3.png` | Sprinter sprites (top = flying stride, middle = set, bottom = marks) |
| `icons/` | PWA icons: `icon-192/512` (any), `icon-maskable-512` (extra padding for Android masks), `apple-touch-icon` (180, opaque), `favicon-32` |
| `server_https.py` | Local HTTPS dev server (port 8443, self-signed cert) |
| `certs/` | Self-signed certificate + key — **dev only, never commit the key** |

## Run locally

```bash
python3 server_https.py
# then open https://<mac-ip>:8443 on the phone and trust the self-signed cert once
```

Service workers require HTTPS (or localhost), hence the TLS dev server.

## Tuning

- Sprinter sizes: `SPRZ` constant at the top of the script (per-pose zoom, `s1` = top sprite).
- Colors, timings, geometry: see the commented sections in `index.html`.
