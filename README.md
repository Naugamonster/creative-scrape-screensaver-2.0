# CreativeScrape Screensaver 2.0

**An ambient-inspiration experience.** A slowly rotating 4×4 mosaic of beautiful, strange, and inspiring imagery — curated for supreme design aesthetic. **Watch it live in your browser, or install it as a native macOS screensaver.** A modern, open-source revival of the original [CreativeScrape](https://web.archive.org/web/20080823162515/http://creativescrape.com/) (2008) by Amy Hoy & Thomas Fuchs.

> Your screen becomes a self-refreshing mood board.

<img width="576" height="559" alt="creative-scrape" src="https://github.com/user-attachments/assets/36616674-5b56-4e95-85e7-10ff2483c322" />

---

## What it does

- Fills your screen with a **4×4 grid of 16 images** (optional 8×8, or auto-fit to your display).
- Every **3 seconds** one image gently **zooms** forward and recedes.
- The pool **refreshes** as images cycle, so it rarely repeats.
- **Click any image** to enlarge it and reveal its **source link**.

CreativeScrape today, as it was in the beginning, never copies, stores, or modifies images. Like a feed reader, it simply displays them from their original locations.

---

## Two ways to watch

### 1. In your browser — no install 🌐

Just like the original creativescrape.com, CreativeScrape lives on the web. **Open the live page, expand your browser to fullscreen, and sit back** — the grid loads, the images begin their slow zoom, and you've got an ambient art show running. Nothing to download, nothing to configure.

> **▶ Watch the live version:** _add your GitHub Pages / Cloudflare Pages URL here once published_
>
> Running it locally instead? Just open `web/index.html` in any modern browser and go fullscreen — it's the exact same engine.

The browser version runs anywhere a modern browser does — Mac, Windows, or Linux.

### 2. As a macOS screensaver 🖥️

Install the `.saver` and CreativeScrape takes over automatically whenever your Mac goes idle — the same experience, running natively. See the install steps below.

---

## Requirements (macOS screensaver)

- **Apple Silicon Mac** (M-series).
- **macOS Tahoe (26) or later.**

*(The browser version has no such requirements — any current browser works.)*

---

## Install the macOS screensaver

CreativeScrape is distributed as a **free, unsigned** screensaver (no App Store, no paid developer account — just like the 2008 original). Because it's unsigned, macOS Gatekeeper will ask you to confirm the first time. This is normal for indie screensavers.

1. Download the latest **`CreativeScrape2.0.saver`** from the [Releases page](../../releases).
2. **Double-click** it. macOS may say it "cannot be opened because it is from an unidentified developer."
3. Open **System Settings → Privacy & Security**, scroll to the **Security** section, and click **"Open Anyway"** next to the CreativeScrape message.
   - Alternatively: **right-click** the `.saver` → **Open** → **Open** in the dialog.
4. Confirm you want to install it (choose **install for this user** if asked).
5. Go to **System Settings → Screen Saver**, pick **CreativeScrape**, and you're set.

> Prefer not to install anything? Use the **browser version** instead — see [Two ways to watch](#two-ways-to-watch) above.

---

## Settings

Available in the screensaver's configuration panel:

- **Grid layout:** `4x4` (default), `8x8`, or `auto` (detects your screen size and optimizes).
- **Zoom interval:** default **3s** (matches the original).
- **Pool refresh:** default ~**1 minute** turnover (matches the original).

---

## A note on content & safety

The image set is **hand-curated** for design quality. It's intended to be safe for all audiences — but, as with any image feed, 100% SFW can't be absolutely guaranteed.

---

## How it works (for the curious)

CreativeScrape is a picture frame around a tiny web app:

1. **`config.toml`** — the curated list of image sources (folders and URLs).
2. **`build.sh`** — turns it into **`feed.json`**, a list of `[imageURL, sourceLink, width, height]`.
3. **The engine** (`web/`) — loads `feed.json`, renders the grid, runs the zoom loop, and loads each image **directly from its host**.
4. **The `.saver`** — a native `WKWebView` wrapper that runs the engine as your screensaver.

No server, no accounts, no tracking, no cost. See [`CreativeScrape_PRD.md`](CreativeScrape_PRD.md) for the full design.

---

## Roadmap

- [ ] In-app settings UI (no config-file editing needed)
- [ ] Optional live/auto-refreshing feeds (RSS, Flickr, Are.na, Unsplash, Reddit) via a hosted builder
- [ ] Localization (the UI is i18n-ready)

---

## Credits

Original concept and 2008 implementation by **Amy Hoy** and **Thomas Fuchs**. This is an independent, from-scratch revival for modern macOS; no original code is reused.

## License

[MIT](LICENSE) — free to use, fork, and share.
