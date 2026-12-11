<h1 align="center">DiDo by DigitalDon</h1>

<p align="center"><b>Discover. Analyze. Trade.</b><br>
See who holds a token, what the chart says and where the zones are, across ten chains, in one surface.</p>

<p align="center">
  <a href="https://dido.surf"><img alt="Live at dido.surf" src="https://img.shields.io/badge/live-dido.surf-111111?style=flat-square"></a>
  <img alt="DiDo version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbambini-tech%2Fdigitaldon-public%2Fmain%2Fversions.json&query=%24.components.dido.version&label=DiDo&color=111111&style=flat-square">
  <img alt="Ten chains" src="https://img.shields.io/badge/chains-10-111111?style=flat-square">
  <a href="https://github.com/bambini-tech/digitaldon-public/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/bambini-tech/digitaldon-public?label=latest%20release&color=111111&style=flat-square"></a>
</p>

<p align="center">
  <a href="https://dido.surf"><b>Open DiDo</b></a> ·
  <a href="#what-you-can-do-in-dido">What you can do</a> ·
  <a href="#on-your-phone">Phone</a> ·
  <a href="#supported-chains">Chains</a> ·
  <a href="#the-digitaldon-family">The family</a> ·
  <a href="#versions-and-releases">Releases</a> ·
  <a href="https://digitaldon.gitbook.io">Docs</a>
</p>

<p align="center">
  <img src="docs/screenshots/dido-token.webp" width="100%" alt="DiDo on dido.surf showing the holder map of a Solana token: wallets drawn as bubbles sized by their share of supply, connected wallets grouped into clusters, with a candlestick chart and the entry and target zones in a panel on the right.">
</p>
<p align="center"><sub>A scanned token in DiDo: its holder map, with the chart and trade zones beside it.</sub></p>

Welcome! **DiDo** is the DigitalDon trading surface. Paste a ticker, a contract
or a wallet and DiDo gives you a straight answer: **who holds the token**, a
**signal score from 0 to 100**, an **entry zone** and a **take-profit zone** for
the short and the long term, and what is wrong with it, all on one screen and
without a dashboard to configure.

It is built for people who want to discover tokens intuitively and still act on
what they find: no wall of indicators, just a field to explore, a map of the
holders and a plan you can read in seconds.

## About this repository

This is the **public home of DigitalDon**. It holds the user documentation, the
widget examples and a running record of what we ship, release by release. The
products themselves are built in a private repository, and this one is updated
automatically from our release pipeline on every release.

| If you want to | Go to |
|---|---|
| Try DiDo | [dido.surf](https://dido.surf) |
| Learn how to use the products | [`docs/`](docs/) · [digitaldon.gitbook.io](https://digitaldon.gitbook.io) |
| See what changed in a release | [`changelog/`](changelog/) · [Releases](https://github.com/bambini-tech/digitaldon-public/releases) |
| Put the analysis on your own website | [Add it to your site](#add-it-to-your-site) |

## What you can do in DiDo

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/dido-field.webp" alt="The DiDo home: a field of glass bubbles, each one a token, with the trending tokens in a strip above and the picks glowing."></td>
    <td width="50%"><img src="docs/screenshots/dido-cards.webp" alt="The DiDo home in cards view: tokens grouped by what to do now, such as at their entry or at support, each card with its score, price and a bar showing where the price sits between buy zone and sell level."></td>
  </tr>
  <tr>
    <td align="center"><b>The field.</b> Every token the board has read, as one drifting field. The picks glow; trending tokens run along the top.</td>
    <td align="center"><b>Cards.</b> The same read as a list, sorted by what to do now.</td>
  </tr>
</table>

### Discover

Open DiDo and the market is already there. A field of tokens shows what is
trending and what the groups are calling, and the picks worth a look right now
glow. Switch to **Cards** for the same read as a list, sorted by what to do
next. Search any ticker, contract or wallet with `/`, put a token on your
watchlist with `s`, and everything you open lands under *Opened lately*.

### Analyze

- **Who holds it.** The live holder map is the ground of every token page. Each
  holder is a bubble sized by its share of supply, wallets that move together
  are drawn as a group, and insiders, snipers and fresh wallets are marked.
- **The plan.** A score out of 100, a short-term and a long-term entry and
  target zone drawn on the chart, and the reasons behind the number. When
  there is no honest setup, DiDo says so instead of inventing one.
- **The reality check.** Liquidity, market cap and buy and sell pressure,
  alongside the chart, so you can see whether the chart even matters.
- **Any wallet.** Paste a wallet and read what it holds.

### Trade

Buy and Sell sit under the price on every token page, with amounts in dollars or
in the coin. DiDo works with your own wallet: it shows what a trade will do
before you confirm, and your wallet always asks before anything is sent.

## On your phone

DiDo works on a phone in the browser: a scanned token opens on its holder map,
and the chart is a sheet you pull up from the bottom. For a native experience
there is **[DiDo Mobile](https://github.com/bambini-tech/dido-mobile)**, the
Android app built for the Solana Seeker.

<p align="center">
  <img src="docs/screenshots/dido-mobile-home.webp" width="260" alt="DiDo on a phone: the search bar and trending strip on top, the field of tokens below.">
  &nbsp;&nbsp;
  <img src="docs/screenshots/dido-mobile-token.webp" width="260" alt="A scanned token on a phone: the holder map fills the screen, with the chart and trades as sheets at the bottom and Buy and Sell under them.">
</p>

## Supported chains

DiDo reads ten chains, and a contract address resolves to the chain where the
token actually trades.

| | Chains |
|---|---|
| **Always on** | Solana · Ethereum · Base |
| **Also on** | BSC · Robinhood Chain · Arbitrum · Mantle · Arc · Quai Network · Elysium |

How deep the holder analysis goes differs a little per chain. The details are in
[`docs/start/chains.md`](docs/start/chains.md). Tokenized stocks are covered
too, see [`docs/start/stocks.md`](docs/start/stocks.md).

## The DigitalDon family

The same analysis runs everywhere we ship it. The same token at the same moment
scores the same in every product below, and that is checked automatically before
any change goes out.

| Product | What it is | Open it |
|---|---|---|
| **DiDo** | The trading surface: discover, analyze, trade | [dido.surf](https://dido.surf) |
| **DiDo Mobile** | DiDo as a native Android app for the Solana Seeker | [bambini-tech/dido-mobile](https://github.com/bambini-tech/dido-mobile) |
| **ZUUM** | Zoom into any Solana candle and see which wallets moved it | [zuum.digitaldon.net](https://zuum.digitaldon.net) · [source](https://github.com/bambini-tech/zuum) |
| **Web Analyzer** | The full analysis in a browser, nothing to install | [analyzer.digitaldon.net](https://analyzer.digitaldon.net) |
| **Telegram bot** | `/don <token>` in a DM or in your group, with auto-scan and a caller leaderboard | [@DigitalDonAnalyzeBot](https://t.me/DigitalDonAnalyzeBot) |
| **Widget** | The analysis card or the holder map on your own site | [Add it to your site](#add-it-to-your-site) |

New here? Start with the [quickstart](docs/start/quickstart.md), then read
[the analysis card](docs/using/analysis-card.md) and
[holder analysis](docs/using/holder-analysis.md). Questions are answered in the
[FAQ](docs/faq.md).

## Add it to your site

The **widget** puts the analysis card or the holder map on your own website.
Paste one script tag and the card runs on load. It is free and needs no key. It
runs in a sandboxed iframe on our origin, reads nothing from your page and sets
no cookies.

```html
<script async src="https://widget.digitaldon.net/embed.js"
        data-chain="solana"
        data-address="EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
        data-theme="dark"></script>
```

See it live at [widget.digitaldon.net/demo](https://widget.digitaldon.net/demo),
read the [widget guide](docs/using/widget.md) and copy a working page from
[`examples/widget/`](examples/widget/). **Building with a coding assistant?**
Point it at [`AGENTS.md`](AGENTS.md) first. [`llms.txt`](llms.txt) is the short
index.

## What's in here

```
docs/              the full user documentation (also at digitaldon.gitbook.io)
examples/          copy-paste widget integrations
changelog/         one changelog per component, same versions as our releases
AGENTS.md          widget integration guide for developers and coding models
llms.txt           short index of this repository for language models
versions.json      the current version of every component
```

## Versions and releases

DigitalDon ships as independently versioned components. Each has its own
changelog here and its own tag prefix, and every release is published as a
GitHub Release in this repository. The current version of each is always in
[`versions.json`](versions.json).

| Component | Changelog | Tags |
|---|---|---|
| DiDo | [`changelog/dido.md`](changelog/dido.md) | `dido/vX.Y.Z` |
| DiDo backend | [`changelog/dido-backend.md`](changelog/dido-backend.md) | `dido-backend/vX.Y.Z` |
| Web Analyzer | [`changelog/webapp.md`](changelog/webapp.md) | `webapp/vX.Y.Z` |
| Telegram bot | [`changelog/bot.md`](changelog/bot.md) | `bot/vX.Y.Z` |
| Widget | [`changelog/widget.md`](changelog/widget.md) | `widget/vX.Y.Z` |
| Website | [`changelog/website.md`](changelog/website.md) | `site/vX.Y.Z` |

The **`engine_version`** in `versions.json` is the analysis contract. When it
moves, scores for the same input may change.

## Contributing and support

This repository is published from our release pipeline, so pull requests cannot
be merged here. **Issues are welcome**: open one for questions, bugs or ideas,
or reach us through [digitaldon.net](https://digitaldon.net).

## Disclaimer

Nothing DigitalDon produces is financial advice. It is a tool that reads charts
and chain data faster than you can, and it has no idea what is about to be
announced on X. Always do your own research. The full text is in
[`docs/disclaimer.md`](docs/disclaimer.md).

---

<p align="center"><sub>A <a href="https://digitaldon.net">DigitalDon</a> project · <a href="https://dido.surf">DiDo</a> · <a href="https://analyzer.digitaldon.net">Web Analyzer</a> · <a href="https://t.me/DigitalDonAnalyzeBot">Telegram</a> · <a href="https://zuum.digitaldon.net">ZUUM</a></sub></p>
