# chome-dino

A **direct, self-contained mirror of `chrome://dino/`** — the Chromium offline
dinosaur game — playable from any static host (GitHub Pages included).

Everything lives in [`index.html`](index.html): HTML, CSS, JavaScript (the
actual game code from Chromium), the sprite sheets and the sound effects
(inlined as base64 `data:` URIs). No build step, no external requests, no
server-side code. Open it and press <kbd>Space</kbd>.

## Play it

- **GitHub Pages:** point Pages at this branch/repository (Settings → Pages →
  *Deploy from a branch* → select the branch and `/ (root)`), then visit
  `https://<user-or-org>.github.io/chome-dino/`.
- **Locally:** just open `index.html` in a browser, or serve the folder, e.g.
  `python3 -m http.server 8000` and visit <http://localhost:8000>.

## What the mirror is (and how faithful it is)

In Chromium, `chrome://dino/` is not a separate app: it is the **network error
page** rendered for `net::ERR_INTERNET_DISCONNECTED`
(`content/browser/webui/network_error_url_loader.cc` simulates the error when
the real error doesn't occur), using the same template, the same CSS and the
same TypeScript game code as the offline page, with `chrome://dino`'s page data
injected (`components/error_page/common/localized_error.cc`,
`show_game_instructions == true`). Chromium inlines the whole page into a
single HTML file at build time (grit `flattenhtml`, which is why the upstream
`<audio>` sources are `data:` URIs — the game decodes them with `atob`).

This repository reproduces that artifact byte-source-faithfully:

| Piece | Source (`chromium/chromium` @ `b9ff831f6b6a8a1639262300bb1758fab19d3d7a`, Chrome 160.0.8190.0) |
| --- | --- |
| Page structure & offline resources block | `components/neterror/resources/neterror.html` |
| Styles | `interstitial_core.css`, `interstitial_common.css`, `neterror.css` (grit `<if expr>` blocks resolved for desktop) |
| Game code | `components/neterror/resources/dino_game/*.ts` + `neterror.ts` + `constants.ts`, bundled from upstream sources with esbuild (Lit 3) |
| WebUI helpers | `ui/webui/resources/js/{assert,load_time_data,util}.ts` |
| Sprites & sounds | `images/**`, `sounds/*.mp3` — inlined as `data:` URIs, exactly like the flattened upstream page |
| Page data | English `chrome://dino/` strings (`Press space to play`, a11y strings, `iconClass: "icon-offline"`, `isOfflineError: true`, `errorCode: ""`) inlined in place of the C++-injected `loadTimeDataRaw` |

Because the `<title>` is `chrome://dino/`, the game enters **arcade mode** —
exactly like the real page: the heading and buttons fade out and the canvas
scales to fill the window. High score handling mirrors Chrome's behavior:
tap the high score twice on the game-over screen to erase it.

### Intentional deviations (all required by the fact that this is a static host)

1. **`window.loadTimeDataRaw`** is a static literal instead of being appended
   to the document by the browser process (`webui::GetLocalizedHtml`).
2. **`window.errorPageController`** — a mojo-backed object Chromium installs on
   error pages to persist the high score in a profile preference — is replaced
   by a ~40-line shim that stores the high score in `localStorage`
   (`dino-high-score`). All button callbacks are inert no-ops, just like the
   buttons are invisible on `chrome://dino/` anyway.
3. The `<if expr>` preprocessor conditionals were resolved for a desktop
   (non-iOS, non-Android) build, matching what Chromium produces for desktop
   Chrome.
4. The bundle is not minified, for transparency. Functionally identical.
5. High-DPI (`devicePixelRatio > 1`) and dark/inverted mode work as upstream.

No analytics, no network calls, no chrome-protocol APIs.

## Repository layout

```
index.html                 The complete mirror (self-contained, works on GitHub Pages)
LICENSE                    Unlicense (applies to this repository's own files)
THIRD-PARTY-NOTICES.md     Chromium (BSD) + Lit (BSD-3) license texts
README.md                  This file
```

The Chromium-derived code and assets embedded in `index.html` remain under
their original BSD-style licenses; see `THIRD-PARTY-NOTICES.md`.
