# PhotoSite — State File

**File:** `photosite_state_20261217a.md`
**Date:** 2026-12-17
**Produced by:** Claude Code (shipped v1.3.2→v1.3.7 to production; introduced the **host-based dev/prod split** and **transparent gear stills**; gear/About layout tuning).
**Supersedes:** `photosite_state_20261123a.md` (which was at v1.3.1, not yet shipped)

> **This is the single handoff doc.** Read §1 for current status, §5 for how the project works. When you
> finish a sizeable task, write the NEW state file (protocol in §6) — don't edit this one; carry §5 forward.

---

## 1. Current status

**Both `main` and `dev` are at `v1.3.7`, LIVE.** `main` is level with `dev` (nothing ahead).
- **Production (`main` → GitHub Pages → bendentremont.com): LIVE at `v1.3.7`**, CNAME intact.
  Footer shows **`v1.3.7`** (bare); nav is **Photos · About** (Videos tab gated off — see §2c).
- **Dev (`dev` → Cloudflare Pages → dev.bendentremont.com): `v1.3.7`.** Footer shows **`v1.3.7 dev`**;
  nav is **Photos · Videos · About**.
- **Same files on both branches** — the dev/prod difference is decided at RUNTIME by hostname (§2c). So
  promoting dev → main is a clean merge with nothing to hand-strip.
- Content: 4 heroes + **55 grid items** on the Photos tab (incl. 4 `IMG_0000` portrait + 3 `IMG_0001`
  landscape "COMING SOON" placeholders + 1 loop tile), 11 clean `[L P P L M]` groups (22L : 22P : 11M).
  **3 videos** exist in `manifest.videos` and show on the Videos tab **on dev only**. Titles/specs show
  only in the lightbox.

---

## 2. What changed since v1.3.1 (the previous state file)

### a. Gear + About tuning (v1.3.2 → v1.3.7)
- **Gear stills scaled to each other & bottom-aligned.** The `.gear-grid` is `align-items: end` (both
  stills sit on one baseline). Sizing/positioning is done with **per-element CSS transforms** (not source
  framing): camera `scale(0.85)` + a `translateY`, lens `scale(1.05)`; each caption has its own
  `translateY`. These are the live tuned values in `styles.css` (`.gear-col--r10` / `--sigma`) — adjust
  them for any further "nudge X by N px" requests. All transforms are **reset in the mobile media query**
  (stacked layout: Sigma over R10).
- **About copy rewrite** (3 short paragraphs: "I'm Ben. Welcome to my catalogue!" / "This site allows me
  to showcase…" / "The media on this site is original and protected…"). The intro is a **thin 300px
  centred column**, and as of v1.3.7 the text is **center-aligned** (`.about-block--intro`).

### b. ★ Transparent gear stills (v1.3.7) — fixes forced dark mode
- The gear product shots had a **white studio background** → under a viewer's forced-dark tool (e.g.
  Safari auto dark mode, which darkens the page but leaves images alone) they showed as **white
  rectangles**. Fixed by removing the background so the stills are **transparent WebP**.
- `build.py` now has **`_remove_white_bg()`**: flood-fills from the four corners (so only background
  *connected to the edges* is removed — interior whites like the "Canon"/"EOS R10" lettering, hot-shoe,
  and printed lens markings are preserved), then erodes the edge 1px + feathers so no light halo survives
  on dark. **Pure Pillow** (no numpy/rembg). `_save_image()` was changed to **keep the alpha channel for
  WebP** (it used to flatten RGBA→RGB). Gear pipeline is now: trim → resize → `_remove_white_bg` → save.
- On the normal white site the transparent stills look **identical** to before (Ben prefers that look).

### c. ★ Host-based dev/prod split (v1.3.6) — the key architectural change
- `script.js` computes **`IS_DEV`** from `location.hostname` (true for dev.bendentremont.com, `*.pages.dev`,
  localhost, `file://`; false for bendentremont.com). An early IIFE then:
  - **dev:** appends **" dev"** to the footer version (HTML span holds just the number, e.g. `v1.3.7`).
  - **prod:** **removes** the Videos nav button + `#view-videos` from the DOM → nav is **Photos · About**
    (Photos takes the old Videos slot). `renderVideos()` guards against the now-missing `#grid-videos`.
- **Why:** Ben wanted the Videos tab + "dev" marker off main, but without fragile per-release code
  surgery. He explicitly chose this **robust runtime approach** over physically stripping code (he accepts
  the Videos markup still exists inertly in main's source). **Promotion stays a clean `git merge`.**
  Confirmed working on live production this session.

### d. Temporary px ruler (added & removed)
- A red px measurement overlay was briefly added to `index.html` for precise gear positioning, then
  **removed before the v1.3.5 release**. If you ever add a dev-only measurement aid again, mark it clearly
  and strip it before shipping (or better, gate it behind `IS_DEV`).

---

## 3. Open items / known issues

- **BUILD ENV:** machine Python has **Pillow 13.0.0** (confirmed 2026-12-17). **No numpy, no rembg** — so
  background removal is the pure-Pillow flood-fill above, not AI matting (fine for these clean
  dark-on-white product shots). **ffmpeg still absent → videos CANNOT be re-encoded here.** The 3 tape
  clips are already built + watermarked in `videos/`; to rebuild images without clobbering them,
  `touch videos/*.mp4` first so the mtime check skips the transcode (otherwise `process_video` falls back
  to a RAW `shutil.copy2` and loses the watermark). After any rebuild, confirm `git status videos/` clean.
- **Regenerating gear only** (without a full build): a standalone runner can `import build` and call
  `build._trim_white_border → _resize_long_edge → _remove_white_bg → _save_image` over the gearPhotos —
  avoids touching videos/photos. (Used this session; the pipeline is also baked into `build.py`'s gear
  block so a normal `build.py` run keeps transparency.)
- **Placeholders:** 4 `IMG_0000` (portrait) + 3 `IMG_0001` (landscape) "COMING SOON" tiles are in the
  Photos grid. Replace with real photos when ready (drop in `media/photos/{portrait,landscape}/`, swap the
  placeholder lines in layout.txt for real ids, rebuild).
- Custom zoom viewer + hero slide are **touch-gesture features unverifiable by the preview** — dialed in
  by Ben on an iPhone. Any change to lightbox/hero touch code needs manual phone verification.
- The re-interleave assumes every group is `[L P P L M]` (2:2:1).
- **Preview gotcha:** the grid builds in `requestAnimationFrame`, throttled in a backgrounded tab (About
  often paints progressively in screenshots). For truth, verify via **DOM/JS eval** (getBoundingClientRect,
  counts) and use a **foreground** preview for real screenshots.

---

## 4. Next steps (none pending; ideas)

1. Replace the `IMG_0000`/`IMG_0001` placeholders with real photos.
2. (Optional) install ffmpeg so videos can be re-encoded (e.g. if a new clip is added).
3. Ben decides per-version what's dev-only vs promoted; the Videos tab is currently **dev-only by design**
   (via the §2c gating), while everything else promotes to main on merge.

Reminder: develop on `dev`, **`git checkout main && git merge dev`** to publish (verify `CNAME`
survives before pushing — it lives only on `main`; ~60 s to go live, GitHub Pages can take 1–3 min).
Bump the footer version span + `?v=` on `index.html`'s asset links on every CSS/JS/manifest change (the
runtime adds " dev" on the dev host — don't bake it into the span). **Ben is fine with the live preview
panel — use it whenever it helps verify.**

---

## 5. How the project works (architecture, pipeline, gotchas)

*The code is the ultimate source of truth; this is the curated map + the non-obvious bits.*

**Shape.** A **static** site — plain HTML/CSS/vanilla JS, no framework, no bundler, no server.
`build.py` is the only "backend": it turns source photos into web assets + a manifest the page reads.
Everything must keep working when `index.html` is opened directly via `file://`.
- **`manifest.js`, not `.json`** — browsers block `fetch()` over `file://`, so the manifest is a JS file
  assigning `window.PHOTOSITE_MANIFEST = {…}`, loaded via a plain `<script>` tag.
- Keep this model — no framework / server rewrite without explicit say-so. Local testing = open
  `index.html` (or a static server for the preview pane).

**Dev vs prod (host-based, §2c).** Same files ship to both branches. `script.js` → `IS_DEV` (by hostname)
decides the live difference: dev gets a " dev" footer suffix + the Videos tab; prod gets neither (Videos
nav + `#view-videos` removed from the DOM). To change what's dev-only, edit the `IS_DEV` block near the
top of `script.js`. **Don't** hand-strip anything when promoting — just merge.

**Files.** `index.html` (shell: top bar with 3 tabs [pics/videos/about] — **Videos is runtime-removed on
prod**; hero, `#grid`, `#view-videos` with `#grid-videos`, About incl. gear `<img>`s, footer `.footer-version`
span holds the **bare** version number, lightbox markup; `viewport-fit=cover`; self-hosted font preload;
loads manifest.js then script.js) · `styles.css` (all styling; `@font-face` self-hosted DM Sans 400/500;
`:root` var theming; mobile media query at `max-width:700px`; `env(safe-area-inset-*)` on fixed bars;
`.gear-photo` stills with **per-element transforms** for sizing/position; `.about-block--intro` centred
300px column) · `script.js` (one IIFE; `IS_DEV` gating at top). `manifest.js` + `thumbnails/ photos/
videos/ gear/` are **generated — never hand-edit**. `fonts/` (2 woff2) and `PhotositeCatalogue/`
(gitignored ~700 MB UNWATERMARKED source) also live in the repo.

**Catalogue source.** `PhotositeCatalogue/` (in-repo, `.gitignore`'d — never commit/publish). `build.py`
resolves it as: `PHOTOSITE_SOURCE` env → `<script dir>/PhotositeCatalogue` → legacy
`~/Documents/PhotositeCatalogue`. Gear source lives at `media/about/gear/gearPhotos/` (`gearVideos/` is
Ben's backup of the old spinning clips — ignored by the build, deletable).

**script.js rendering (two grids).** `renderGridInto(list, gridEl, lbList, offset)` is the shared engine;
`renderPhotos()` paints `#grid` from `allItems` (= `manifest.photos`, photos + loop) and `renderVideos()`
paints `#grid-videos` from `videoItems` (= `manifest.videos`) — and **no-ops if `#grid-videos` is absent**
(prod). Each tile's click calls `openFrom(lbList, index)`, setting the active lightbox list (`items`) to
that grid's set before opening — so Photos (heroes + photos) and Videos (clips) navigate independently.
`onResize` re-renders both. `setActiveView` toggles `.view`/nav and plays/pauses `#grid-videos video`
(they're `preload=none`, so this is also when they first download). Loop timers cleared only in
`renderPhotos`.

**Build pipeline (`build.py`; needs Pillow; ffmpeg only for videos).** Reads the catalogue → regenerates
`thumbnails/` (≤1200px, q82), `photos/` (≤2400px, q88) **as WebP** (`IMAGE_EXT`, `_save_image()`), `videos/`
(libx264 crf23 `-preset slow` `+faststart` — only re-encodes when source newer than output), `gear/`
(stills → WebP `GEAR_LONG_EDGE`/`GEAR_QUALITY`, **unwatermarked, transparent** — see below), and
`manifest.js` (`heroes`, `photos`, `videos`); then prunes stale/old-format outputs. Per photo: EXIF,
auto-orient, resize (LANCZOS), bake visible **© watermark + EXIF Copyright/Artist**, content-hash `?v=`.
Manifest per-photo `exif` is only aperture/iso/shutter/focal. Parallelized; manifest order authoritative.
- **Gear stills:** `_trim_white_border` → `_resize_long_edge(GEAR_LONG_EDGE)` → **`_remove_white_bg`**
  (corner flood-fill → transparent, erode+feather, protects interior whites) → `_save_image` (**keeps
  alpha for WebP**). Unwatermarked (product shots). Referenced directly as `gear/<name>.webp` in index.html.
- **layout.txt**: BUCKETED BY TYPE then re-interleaved. Blocks: heroes → landscape-like (small landscapes
  + loop) → portraits → mediums → **videos (own tab)**. Build rebuilds `[L P P L M]` groups
  (`group g = land[2g], port[2g], port[2g+1], land[2g+1], med[g]`). Videos take no role tag (detected by
  extension) and route to `manifest.videos`, NOT the grid.
- **Reserved media subfolder names (any depth):** `archive` (hidden), `loop` (cycling tile), `gear`
  (About stills). `_find_media_subdir(name)` locates loop/gear anywhere. **Edit-suffix rule:**
  `_canonical_stem()` strips `_DxO…` and trailing `-<n>` → bare `IMG_NNNN`.

**Rendering & lightbox.** One masonry engine, 2 columns, `grid-auto-rows:1px`, vertical reserve = column
gap (equal gutters). Grid renders at FINAL viewport width (`scrollbar-gutter: stable`). No captions in the
grid/hero — titles/specs only in the lightbox. Hero: auto-advance cross-fades, mobile drag slides, desktop
hover-swell; slides 2–4 load lazily via `ensureHeroLoaded()`. Lightbox: videos muted + captioned "Hi-8";
photos/loop show title + specs; custom pinch-zoom/pan/tap-reset/double-tap on touch (`Z_MAX=6`). Videos
carry a content-hash `?v=`; the static host ignores the query string.

**Deploy.** dev → Cloudflare Pages (dev.bendentremont.com); main → GitHub Pages (bendentremont.com).
**Deploy is a merge, not fast-forward**; `CNAME` (=bendentremont.com) lives **only on `main`** — always
`cat CNAME` after merging, before pushing. Bump footer version span + `?v=` on index.html asset links on
every CSS/JS/manifest change. The version **" dev" suffix is added at runtime** on the dev host — the HTML
span stays the bare number.

**Performance posture.** Stills WebP; fonts self-hosted (400/500); hero slides 2–4 deferred; Videos-tab
clips `preload="none"`; gear lightweight transparent WebP stills. Ben has **declined any change that
reduces image/video quality** (srcset/smaller thumbs, higher CRF, lower resolution, AVIF) — off-limits
without a fresh ask.

**Aesthetic.** "Ben's Place" — minimalist, VSCO-inspired, wildlife/nature. Restraint, white space, photos
do the talking. Preserve the static/no-framework/`build.py`/`file://` model and the watermark +
EXIF-copyright protection on derivatives.

---

## 6. State-file protocol

- Files live in `state/`, named `photosite_state_YYYYMMDD<letter>.md` (letter increments within a day).
  **Latest = highest date, then highest letter** — read that one first.
- After a sizeable task, **write a NEW file** (name what it supersedes in the header). Don't edit old
  ones. **Carry §5 forward** (lightly updated) so the architecture context rides with the latest file.
