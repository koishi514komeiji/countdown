[Uploading README.md…]()
# 倒计时 · Countdown

A single-file, dependency-free static countdown page — one HTML file, no build step, no framework, no bundler. Drop it anywhere and open it.

> **2,222 lines / ~93 KB** · vanilla JS (ES5-compatible syntax) · zero runtime dependencies

---

## Table of Contents

- [Layout](#layout)
- [Features](#features)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Element Scaling](#element-scaling)
- [Weather](#weather)
- [Wallpaper](#wallpaper)
- [Architecture](#architecture)
- [Storage & Endpoints](#storage--endpoints)
- [Design Constraints](#design-constraints)
- [Wallpaper Engine / CEF Compatibility](#wallpaper-engine--cef-compatibility)
- [Variant Files](#variant-files)
- [Credits](#credits)

---

## Layout

| Layer | Content |
| --- | --- |
| Background | Bing daily wallpaper (PC 1920×1080, mobile 1080×1920), or a locally uploaded image/video |
| Top-right toolbar | Compact "today + tomorrow weather" chip + ⚙ settings button |
| Center | Title → big day count + `HH:MM:SS` cells → "target date" line |
| Bottom | Italic hitokoto quote with source, plus a "换一句" (another one) button |
| Bottom-right | Bing copyright credit, always rendered in full (wraps, never truncated) |

---

## Features

### Countdown

- Target date `YYYY-MM-DD` with optional `HH:mm[:ss]`; defaults to the next **June 7** (gaokao).
- Ticks every second, re-triggering a small jump animation **only when a digit actually changes**.
- Shows a 🎉 notice once the target moment passes.
- Editable title, and the browser tab title follows it.

### Settings modal

Everything is configured in-page (the gear button, top right):

- Title · target date + time · text color (free-form field plus 8 preset swatches)
- Alignment: left / center / right
- Quote auto-switch interval (off / 15s / 30s / 1min / 5min / 10min / 30min)
- Wallpaper upload (image or video) with a "restore Bing wallpaper" action
- Element scaling — see [below](#element-scaling)

Save persists to `localStorage`; Cancel, <kbd>Esc</kbd>, or a backdrop click reverts to the state captured when the modal opened.

### Quote

- Loaded from [Hitokoto](https://hitokoto.cn/) on first paint.
- Manual "换一句" button, plus optional timed auto-switch.
- Auto-switch **pauses while the tab is hidden**; a manual click restarts the timer.
- Back-to-back duplicates are suppressed (cache-busting parameter, up to 3 retries, 5-entry recent history).

### Weather

- Auto-geolocation on load, reverse-geocoded to a place name.
- Falls back to **广西桂林 · 灵川** when permission is refused, geolocation is unavailable, or the visitor is outside mainland China.
- Compact chip shows today *and* tomorrow; clicking opens a detail modal (current conditions, both days, sunrise/sunset) with a "relocate" button.

---

## Quick Start

### 1. Direct

Open `index.html` in a browser. That's it.

> Geolocation requires a secure context — `https://` or `localhost`. Over `file://` it silently falls back to the default location.

### 2. Cloudflare Pages

Upload `index.html` as-is to a Pages project. No build command, no output directory.

### 3. Cloudflare Worker

The Worker variant is the **recommended** deployment: it can prefetch Bing wallpaper metadata server-side and inject it into the page, which sidesteps the browser CORS restriction entirely.

```js
import HTML from './index.html'; // or inline the string

export default {
  async fetch() {
    return new Response(HTML, {
      headers: { 'content-type': 'text/html;charset=utf-8' },
    });
  },
};
```

Optional enhancement — inject the wallpaper data before the closing `</body>`:

```html
<script>
  window.__BING_DATA__ = { url, copyright, copyrightLink };
</script>
```

When the page detects `window.__BING_DATA__`, it skips its own cross-origin requests and uses the injected values directly.

---

## Configuration

### In-page settings (primary)

Click the ⚙ button. Changes apply immediately, are persisted under `countdown_cfg_v1`, and are restored on the next visit.

### URL parameters (optional prefill)

These only seed the initial state and take priority over saved settings:

| Parameter | Example | Notes |
| --- | --- | --- |
| `title` | `?title=距离考研还有` | Trimmed to 60 characters |
| `date` | `?date=2027-06-07` | Time optional: `?date=2027-06-07 09:00` |
| `color` | `?color=%23ffffff` | `#RGB` or `#RRGGBB` |
| `align` | `?align=left` | `left` / `center` / `right` |

A bare hash such as `#ffffff` is also accepted as a color, since browsers swallow `#` in query strings as a fragment.

---

## Element Scaling

Five range sliders live in the settings modal, each spanning **50%–200% in 5% steps**:

| Slider | Affects |
| --- | --- |
| **Overall** | Multiplies the four dimensions below |
| **Title** | Heading font size |
| **Days** | The large day number and its unit |
| **H: M: S** | Digit cells, colons, labels — plus card padding and min-width |
| **Quote** | Footer quote text |

Implementation notes:

- The effective factor is `overall × per-item`, written to CSS custom properties `--s-title`, `--s-days`, `--s-hms`, `--s-quote`.
- Font sizes are declared as `calc(clamp(...) * var(--s-X))`, so scaling never fights the responsive `clamp()` baseline.
- Dragging previews live; Save persists; Cancel restores the pre-open snapshot.
- Out-of-range or missing values are clamped to 50–200%, and configs written before this feature existed load as 100%.
- "Restore defaults" returns every slider to 100%.

> At 200% combined with both days and h:m:s enlarged, content can overflow on a small screen. Lower the overall slider or reduce the individual factors.

---

## Weather

| Aspect | Detail |
| --- | --- |
| Provider | [Open-Meteo](https://open-meteo.com/) — free, no API key, CORS-enabled |
| Reverse geocoding | [BigDataCloud](https://www.bigdatacloud.net/) client-side endpoint (no key) |
| Cache | Weather 30 min · resolved location 12 h |
| Fallback | `广西桂林 · 灵川` (25.397, 110.318) |
| Mainland check | Time zone must be `Asia/Shanghai` or `Asia/Urumqi` |

The chip renders from cache first to avoid a redundant request on repeat visits.

---

## Wallpaper

### Default: Bing daily wallpaper

Bing's official `HPImageArchive` endpoint sends **no CORS headers**, so the page uses a three-tier fallback chain:

1. `https://bing.biturl.top/?resolution=1920&format=json&index=0&mkt=zh-CN`
2. `https://api.allorigins.win/raw?url=…` (proxying the official endpoint)
3. `https://api.codetabs.com/v1/proxy?quest=…` (second proxy)

Resolution is chosen by viewport: 1920×1080 for desktop, 1080×1920 for mobile. Results are cached for 6 hours. If `window.__BING_DATA__` was injected, all of this is skipped.

The copyright credit is fixed to the bottom right, rendered in full, and allowed to wrap — never truncated with an ellipsis. It is hidden while a custom wallpaper is active, since the image is no longer Bing's.

### Custom upload

- Stored in **IndexedDB** (`countdown_media` → `wallpaper` → key `current`), never uploaded to a server, and survives refreshes.
- Images render into the CSS background layer; videos render into a muted, looping, cover-cropped `<video>` layer.
- Video playback is defensive: multiple sources in sequence, explicit attributes, retry attempts, a 4-second watchdog, and poster/fallback-to-Bing on failure.
- "恢复必应壁纸" deletes the record and returns to the Bing source.

---

## Architecture

The file is organized as 19 numbered modules — 1 font load, 2–7 CSS, 7–11 markup, and 12–19 inside a single IIFE.

| Module | Responsibility |
| --- | --- |
| 1 | Font loading (Noto Sans SC via Google Fonts, mirror fallback) |
| 2–7 | Base styles, quote, copyright, toolbar, weather modal, responsive rules |
| 7–11 | Markup: toolbar, settings modal, main content, quote footer, copyright |
| 12 | Config management — defaults, URL prefill, persistence, `applyConfig()` |
| 13 | Countdown rendering (1 s interval) |
| 14 | Settings modal lifecycle — open/close, form sync, save, reset |
| 15 | Bing wallpaper fetch + copyright rendering |
| 16 | Quote fetching, duplicate detection, auto-switch scheduling |
| 17 | Custom wallpaper upload, IndexedDB, video playback |
| 18 | Weather — location resolution, fetch, render, cache |
| 19 | Unified init: wallpaper → quote interval → weather |

Configuration precedence:

```
URL parameters  →  localStorage (`countdown_cfg_v1`)  →  built-in defaults
```

Everything is normalized in `initialCfg` and applied through a single `applyConfig()` entry point, which also drives `applyScales()`.

---

## Storage & Endpoints

| `localStorage` key | Purpose | TTL |
| --- | --- | --- |
| `countdown_cfg_v1` | All user settings, including `scales` | — |
| `countdown_bing_v1` | Bing wallpaper URL + credit | 6 h |
| `countdown_weather_v1` | Weather payload | 30 min |
| `countdown_weather_loc_v1` | Resolved location | 12 h |

| Service | Endpoint |
| --- | --- |
| Quote | `https://v1.hitokoto.cn/?c=h&c=d&c=i&c=c&encode=json&charset=utf-8` |
| Weather | `https://api.open-meteo.com/v1/forecast?...&forecast_days=2` |
| Geocoding | `https://api.bigdatacloud.net/data/reverse-geocode-client?...` |
| Bing (primary) | `https://bing.biturl.top/?resolution=1920&format=json&index=0&mkt=zh-CN` |

Every storage and network path degrades silently — a failed request or an unavailable `localStorage` / IndexedDB never blocks rendering.

---

## Design Constraints

These were explicit requirements, not accidents:

- **No `backdrop-filter`, no blur anywhere.** Cards use flat translucent fills; all motion is `transform` / `opacity` only. This keeps compositing cheap on low-end devices.
- **Full `prefers-reduced-motion` support** — animations collapse to instant state changes.
- **Responsive backgrounds** — 1920×1080 desktop, 1080×1920 mobile.
- **Copyright always visible** — no `text-overflow`, no ellipsis, wrapping allowed.
- Fonts: **思源黑体 / Noto Sans SC** from Google Fonts, with an `onerror` swap to the `fonts.loli.net` mirror for mainland China.
- Accessibility: `aria-modal` dialogs, labelled controls, `aria-hidden` decorative layers, keyboard dismissal.

---

## Wallpaper Engine / CEF Compatibility

Wallpaper Engine renders through CEF in windowless mode, where native popup widgets and programmatic focus can crash the render process. The page handles this directly:

- **All native popup controls were replaced.** `<select>`, `<input type="date">`, `<input type="time">`, and `<input type="color">` are gone — replaced by chips, segmented radios, and swatch buttons. Range sliders are safe and remain in use.
- **`WE_COMPAT` mode** is detected from the user agent (`/wallpaper\s*engine/i`) or the presence of `window.wallpaperPropertyListener`. When active it adds a `we-compat` class and: skips autofocus, disables large composited animations, skips the geolocation prompt, and hides the native file picker (which CEF cannot display).
- **Global error guards** — `window.onerror`, `unhandledrejection`, and every critical interaction route through `safeCall()` / `reportError()`, surfacing a toast at the bottom instead of a white screen.

Video playback inside Wallpaper Engine required a 1080p60 H.264 transcode at **level 4.2** (level 4.1 caps at 1080p30). The 4K120 original exceeded level 6.0 and would not decode.

---

## Variant Files

Two files are **generated** from `index.html` by scripted patches and should be regenerated rather than hand-edited when the main file changes.

| File | Difference | Required assets |
| --- | --- | --- |
| `index.html` | Bing daily wallpaper, weather with auto-geolocation | none |
| `天子.html` | Bundled video background, default color `#b4ccfe`, left-aligned | `bg-1080p.mp4`, `bg.webm`, `bg-poster.jpg` |
| `无定位版本.html` | Weather pinned to 广西桂林 · 灵川, geolocation disabled, "刷新天气" forces refresh | none |

Bundled video assets:

| File | Size | Spec |
| --- | --- | --- |
| `bg.mp4` | 44.5 MB | 4K 120 fps source (not used at runtime; archival) |
| `bg-1080p.mp4` | 3.3 MB | 1920×1080 60 fps, H.264 High **level 4.2**, 2.76 Mbps |
| `bg.webm` | 3.1 MB | VP9 1080p60 fallback |
| `bg-poster.jpg` | 174 KB | 1920×1080 poster frame |

When importing `天子.html` into Wallpaper Engine, include the three runtime assets alongside it.

---

## Credits

- Wallpaper — [Bing](https://www.bing.com/) daily image; copyright shown on-page as required.
- Quotes — [Hitokoto](https://hitokoto.cn/) · 一言.
- Weather — [Open-Meteo](https://open-meteo.com/); reverse geocoding by [BigDataCloud](https://www.bigdatacloud.net/).
- Typeface — [Noto Sans SC / Source Han Sans](https://fonts.google.com/noto/specimen/Noto+Sans+SC), SIL Open Font License.

Layout and interaction style were inspired by [gaokaoya.cn](https://www.gaokaoya.cn); no source code from that site was copied.
