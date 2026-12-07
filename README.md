# Spellbook · Eve Florea's portfolio (Fall 2026)

Live at **https://eve-florea.github.io/spellbook/**. The address stays the same, so every CV that already links to it keeps working.

## What's in this folder

```
index.html                    the whole site (desktop + mobile in one page)
Evelin-Ioana-Florea-CV.pdf    the CV behind the "View my CV" button
assets/                       artwork, animations, icons, favicon, share image
```

No build step and no dependencies. It's plain HTML, CSS and a little JavaScript.

## Replace the old site (about 5 minutes, all in the browser)

1. Open https://github.com/eve-florea/spellbook
2. Click **Add file → Upload files**.
3. Drag in **everything inside this folder**: `index.html`, `Evelin-Ioana-Florea-CV.pdf`, `README.md` and the whole `assets` folder. Dragging the folder keeps its structure.
4. At the bottom, keep **Commit directly to the main branch**, write a message like `Fall 2026 portfolio`, and click **Commit changes**. The new `index.html` replaces the old one.
5. Optional tidy-up: the old `eve-portrait.jpg` isn't used anymore. Open it, click **⋯ → Delete file**, and commit.

GitHub Pages is already switched on for this repo, so nothing else needs setting. The new version goes live within a minute or two; the **Actions** tab shows a green tick when it's done. If you still see the old site, do a hard refresh (Cmd+Shift+R on Mac, Ctrl+F5 on Windows), because GitHub can cache pages for up to 10 minutes.

## Updating later

- **New CV:** upload a PDF with exactly the same name, `Evelin-Ioana-Florea-CV.pdf`, and it replaces the old one.
- **Copy changes:** edit `index.html` on GitHub (pencil icon). Each line of text appears twice, once in the desktop layout (`<div class="D">`) and once in the mobile layout (`<div class="M">`), so change both.
- To let someone else push updates, add them under **Settings → Collaborators**.

## Notes

- Fonts (Silkscreen, Inter, JetBrains Mono) load from Google Fonts.
- No analytics, no cookies, no tracking.
- Images load as you scroll, so the first screen comes in fast (about 1.2 MB of art in total).
