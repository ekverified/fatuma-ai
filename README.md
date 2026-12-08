# Fatuma v4 Frontend (PWA)

Static site. Edit `BACKEND` near the top of `index.html` to your Render API URL.

## Features in this build
- Install App banner (Chrome `beforeinstallprompt` + iOS Share instructions)
- Mobile layout fixes (safe-area, compact header, FAB/input spacing)
- Paystack: closes plans sheet, verifies payment, shows success modal, returns to chat
- Crisis UI cards + helplines

## Deploy (Render Static Site example)
1. Push this folder as repo root (or set Root Directory).
2. Build: leave empty. Publish: `.`
3. Set any redirects if needed so SPA routes hit `index.html`.
