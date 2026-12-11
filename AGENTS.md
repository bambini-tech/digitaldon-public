# AGENTS.md: integrating DigitalDon

Written for coding assistants and the developers using them. Read this file
first; it links into `docs/` for detail. Everything here targets the
**production** widget below. Nothing in this repository needs to be built or
run to integrate.

## Endpoints

| What | URL |
|---|---|
| Widget loader | `https://widget.digitaldon.net/embed.js` |
| Widget live demo | `https://widget.digitaldon.net/demo` |
| Web Analyzer (for humans) | `https://analyzer.digitaldon.net` |

## What this is for

A website that should show the analysis or the holder map uses the **widget**.
It is free, needs no key and has no rate limit on embedding. DigitalDon offers
no public data API: do not build against the Web Analyzer, the Telegram bot or
any of our internal endpoints.

## Widget

Full reference: [`docs/using/widget.md`](docs/using/widget.md). Working pages:
[`examples/widget/`](examples/widget/).

```html
<!-- token page: pin the token, the card runs on load -->
<script async src="https://widget.digitaldon.net/embed.js"
        data-chain="solana"
        data-address="EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
        data-theme="dark"></script>
```

Rules that matter:

1. **Three ways to mount:** `data-*` on the script tag (mounts in place);
   a `<div data-digitaldon-widget data-…>` container plus the script anywhere;
   or `DigitalDon.mount(target, options)`, which returns a handle. Only
   `mount()` gives callbacks.
2. **Options** (the same names as `data-*` attributes or `mount()` keys):
   `chain` (`solana` `ethereum` `base` `bsc` `robinhood` `arbitrum` `mantle`
   `arc` `elysium`), `address`, `q` (search on load), `tools` (`analysis,holders` |
   `analysis` | `holders`), `view` (`analysis` | `holders`), `theme`
   (`light` | `dark` | `auto`), `search` (`1` | `0`), `height` (px).
3. **Single-page apps:** mount once, then call
   `handle.update({ chain, address })` when the route changes. Call
   `handle.destroy()` on unmount. Do not re-mount per token. The React
   component in `docs/using/widget.md` → *In a framework* is the reference
   shape. SSR frameworks must mount in a client-only effect.
4. **Callbacks:** `onResult({chain, address, symbol, score, thesis, profile,
   engine})` and `onHolders({chain, address, symbol, bubble_risk,
   clustered_pct, top10_pct, clusters})`. Use them to badge your own UI, and
   never present them as DigitalDon advising anyone to buy or sell.
5. **Sizing:** the card fills its container's width (260px minimum; 320 to
   520px looks best) and sets its own height. Do not give the container a
   fixed height or `overflow: hidden`.
6. **A hand-written `<iframe>`** (`https://widget.digitaldon.net/?chain=…&address=…`)
   needs `allow="fullscreen" allowfullscreen` or the fullscreen button is not
   shown. Prefer the loader.
7. **CSP on your page:** allow `script-src https://widget.digitaldon.net` and
   `frame-src https://widget.digitaldon.net`. The widget runs in a sandboxed
   iframe on our origin. It reads nothing from your page and sets no cookies.

## Keeping an integration current

- [`versions.json`](versions.json) lists every component's current version,
  plus `engine_version`.
- [`changelog/`](changelog/) has one file per component. Watch this
  repository's Releases for `widget/v*` (the embed).
- The widget loader is served unversioned from our origin and updates in place, so
  there is nothing to bump on your side.

## Don't

- Don't copy the widget's code or the analysis engine into your project.
  Load `embed.js`; it stays in step with every surface.
- Don't embed any wallet key in client-side code.
- Don't scrape the Web Analyzer or the Telegram bot.
- Don't present a score as financial advice. DigitalDon's output is an
  opinion with arithmetic behind it.
