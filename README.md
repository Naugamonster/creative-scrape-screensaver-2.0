# CreativeScrape Screensaver 2.0

**An ambient-inspiration experience.** A slowly rotating 4×4 mosaic of beautiful, strange, and inspiring imagery — pulled from sources *you* curate. **Watch it live in your browser, or install it as a native macOS screensaver.** A modern, open-source revival of the original [CreativeScrape](https://web.archive.org/web/20080823162515/http://creativescrape.com/) (2008) by Amy Hoy & Thomas Fuchs.

> Your screen becomes a self-refreshing mood board. Point it at your own image folders and curated links; it does the rest.

<img width="576" height="559" alt="creative-scrape" src="https://github.com/user-attachments/assets/36616674-5b56-4e95-85e7-10ff2483c322" />

---

## What it does

- Fills your idle screen with a **4×4 grid of 16 images** (optional 8×8, or auto-fit to your display).
- Every **3 seconds** one image gently **zooms** forward and recedes — the signature loop from the original.
- The pool **refreshes** as images cycle, so it rarely repeats.
- **Click any image** to enlarge it and reveal its **source link**.
- Runs on **whatever you feed it** — a local folder of images (e.g. your MidJourney exports) and/or a curated list of image URLs.

CreativeScrape never copies, stores, or modifies images. Like a feed reader, it simply displays them from their original locations.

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

1. Download the latest **`CreativeScrape.saver`** from the [Releases page](../../releases).
2. **Double-click** it. macOS may say it "cannot be opened because it is from an unidentified developer."
3. Open **System Settings → Privacy & Security**, scroll to the **Security** section, and click **"Open Anyway"** next to the CreativeScrape message.
   - Alternatively: **right-click** the `.saver` → **Open** → **Open** in the dialog.
4. Confirm you want to install it (choose **install for this user** if asked).
5. Go to **System Settings → Screen Saver**, pick **CreativeScrape**, and you're set.

> Prefer not to install anything? Use the **browser version** instead — see [Two ways to watch](#two-ways-to-watch) above.

---

## Adding your own images  ⭐

This is the whole point — CreativeScrape is only as good as what you feed it. There are two ways to add sources, and you can mix them freely.

Open **`config.toml`** and edit the labeled sections:

```toml
# ============================================
#  CreativeScrape — your sources
#  Edit this file, then run:  ./build.sh
# ============================================

# --- 1) LOCAL FOLDERS -----------------------
# Point at folders of images on your Mac.
# Great for MidJourney exports. List as many as you like.
[local_folders]
paths = [
  "/Users/you/Pictures/MidJourney",
  "/Users/you/Pictures/Inspiration",
]

# --- 2) CURATED IMAGE URLS ------------------
# Direct links to publicly available images.
# Optionally include a "source" link shown when the image is clicked.
[[curated_urls]]
image  = "https://example.com/pretty-thing.jpg"
source = "https://example.com/where-i-found-it"

[[curated_urls]]
image  = "https://example.com/another.jpg"
# source is optional

# --- 3) SELF-HOSTED SET (optional) ----------
# If you host your own images (e.g. a Cloudflare R2 bucket
# or any static host), list the folder/base URL here.
[hosted]
base_url = ""   # e.g. "https://img.yoursite.com/collection/"
```

Then generate the feed:

```bash
./build.sh          # reads config.toml → writes feed.json (with a health-check report)
```

The build step **validates every source**, **skips dead ones automatically** so your grid never breaks, and prints a **report** telling you which links passed or failed — handy for testing "will this URL work?" links.

### Keeping a private config
Your personal collection stays yours. Copy `config.example.toml` to `config.toml` (which is git-ignored) and put your private/local paths there. The public repo only ships the example.

---

## Settings

Available in the screensaver's configuration panel (and via `config.toml`):

- **Grid layout:** `4x4` (default), `8x8`, or `auto` (detects your screen size and optimizes).
- **Zoom interval:** default **3s** (matches the original).
- **Pool refresh:** default ~**1 minute** turnover (matches the original).

---

## A note on content & safety

CreativeScrape shows whatever its sources contain. **The default source set is hand-curated and safe.** If you add your own sources, **you are responsible for what they contain** — curate deliberately, the same way the original authors did. (A optional in-browser NSFW filter may be offered in a future release; for now, curation is the control.)

---

## How it works (for the curious)

CreativeScrape is a picture frame around a tiny web app:

1. **`config.toml`** — your human-friendly list of folders and URLs.
2. **`build.sh`** — turns it into **`feed.json`**, a list of `[imageURL, sourceLink, width, height]`.
3. **The engine** (`web/`) — loads `feed.json`, renders the grid, runs the zoom loop, and loads each image **directly from its host**.
4. **The `.saver`** — a native `WKWebView` wrapper that runs the engine as your screensaver.

No server, no accounts, no tracking, no cost. See [`CreativeScrape_PRD.md`](CreativeScrape_PRD.md) for the full design.

---

## Roadmap

- [ ] In-app settings UI (no config-file editing needed)
- [ ] Optional live/auto-refreshing feeds (RSS, Flickr, Are.na, Unsplash, Reddit) via a hosted builder
- [ ] Optional in-browser NSFW filter
- [ ] Shareable community "source packs"
- [ ] Localization (the UI is i18n-ready)

---

## Credits

Original concept and 2008 implementation by **Amy Hoy** and **Thomas Fuchs**. This is an independent, from-scratch revival for modern macOS; no original code is reused.

## License

[MIT](LICENSE) — free to use, fork, and share.

