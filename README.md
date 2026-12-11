<h1 align="center">DigitalDon</h1>

<p align="center"><b>Paste a token. Skip the guesswork.</b><br>
A score out of 100, where to buy, where to take profit, and who really holds it, across ten chains.</p>

<p align="center">
  <a href="https://dido.surf"><img alt="DiDo live at dido.surf" src="https://img.shields.io/badge/DiDo-dido.surf-111111?style=flat-square"></a>
  <a href="https://analyzer.digitaldon.net"><img alt="Web Analyzer" src="https://img.shields.io/badge/Web%20Analyzer-analyzer.digitaldon.net-111111?style=flat-square"></a>
  <a href="https://t.me/DigitalDonAnalyzeBot"><img alt="Telegram bot" src="https://img.shields.io/badge/Telegram-@DigitalDonAnalyzeBot-111111?style=flat-square&logo=telegram&logoColor=white"></a>
  <img alt="Engine version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbambini-tech%2Fdigitaldon-public%2Fmain%2Fversions.json&query=%24.engine_version&label=engine&color=111111&style=flat-square">
  <img alt="API schema version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbambini-tech%2Fdigitaldon-public%2Fmain%2Fversions.json&query=%24.api_schema_version&label=API%20schema&color=111111&style=flat-square">
  <a href="https://github.com/bambini-tech/digitaldon-public/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/bambini-tech/digitaldon-public?label=latest%20release&color=111111&style=flat-square"></a>
</p>

<p align="center">
  <a href="https://digitaldon.net"><b>Website</b></a> ·
  <a href="#the-products">Products</a> ·
  <a href="#dido-the-trading-surface">DiDo</a> ·
  <a href="#build-with-digitaldon">Build with it</a> ·
  <a href="#supported-chains">Chains</a> ·
  <a href="#how-the-analysis-works">How it works</a> ·
  <a href="#versions-and-releases">Versions</a> ·
  <a href="https://digitaldon.gitbook.io">Docs</a>
</p>

<p align="center">
  <img src="docs/screenshots/dido-token.webp" width="100%" alt="DiDo on dido.surf showing the holder map of a Solana token: wallets drawn as bubbles sized by their share of supply, connected wallets grouped into clusters, with a candlestick chart and the entry and target zones in a panel on the right.">
</p>
<p align="center"><sub>DiDo at <a href="https://dido.surf">dido.surf</a>: the holder map of a token, with its chart and trade zones.</sub></p>

Welcome! DigitalDon takes a token (a ticker, a name or a contract address) and
gives you back a straight answer: a chart, a **signal score from 0 to 100**,
an **entry zone** and a **take-profit zone** for the short and the long term,
an **on-chain read** (liquidity, FDV overhang, buy and sell pressure) and a
**wallet-cluster scan** that shows who holds the token and whether those
wallets are connected.

No dashboards to configure and no fourteen indicators to interpret yourself:
one input, one answer. And it is the **same analysis everywhere** we ship it.
The same token at the same moment scores the same in the Telegram bot, the web
apps, the widget, the JSON API and the MCP server. That is checked
automatically before any change goes out.

## About this repository

This is the **public side of DigitalDon**: the place to find every product we
ship, how to integrate with it, and a running record of what changed and when.
The product itself is built in a private repository. This one is published from
our release pipeline, so it is updated automatically on every release, and
nothing here needs the private code to be used.

| If you want to | Go to |
|---|---|
| Try a product | [The products](#the-products) |
| Add the analysis to your website, backend or AI agent | [Build with DigitalDon](#build-with-digitaldon) |
| Understand how a score is made | [How the analysis works](#how-the-analysis-works) |
| See what changed in a release | [`changelog/`](changelog/) and [Releases](https://github.com/bambini-tech/digitaldon-public/releases) |
| Point a coding assistant at us | [`AGENTS.md`](AGENTS.md) and [`llms.txt`](llms.txt) |

## The products

| Product | What it is | Open it |
|---|---|---|
| **DiDo** | The DigitalDon trading surface: discover tokens, read the holder map, check the plan and trade, all in one place | [dido.surf](https://dido.surf) |
| **DiDo Mobile** | DiDo as a native Android app, built for the Solana Seeker, with cross-chain trading from the phone's own wallets | [bambini-tech/dido-mobile](https://github.com/bambini-tech/dido-mobile) |
| **ZUUM** | Zoom into any Solana candle and see which wallets moved it | [zuum.digitaldon.net](https://zuum.digitaldon.net) · [source](https://github.com/bambini-tech/zuum) |
| **Web Analyzer** | The full analysis in a browser: nothing to install, no account, no wallet connect | [analyzer.digitaldon.net](https://analyzer.digitaldon.net) |
| **Telegram bot** | `/don <token>` in a DM or in your group, with auto-scan, PNL cards and a caller leaderboard | [@DigitalDonAnalyzeBot](https://t.me/DigitalDonAnalyzeBot) |
| **Widget** | The analysis card or the holder map on your own site, with one script tag | [`docs/using/widget.md`](docs/using/widget.md) |
| **REST API** | The analysis as JSON, paid per call in USDC over x402 | [`docs/using/api.md`](docs/using/api.md) |
| **MCP server** | A tool an AI agent can call on its own | [`docs/using/mcp.md`](docs/using/mcp.md) |

## DiDo, the trading surface

DiDo at **[dido.surf](https://dido.surf)** is where the analysis comes together
in one place. It opens on a living field of tokens, lets you search any ticker,
contract or wallet, and turns a scanned token into a map of its holders with the
chart and the trade plan beside it.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/dido-field.webp" alt="The DiDo home: a field of glass bubbles, each one a token, with the trending tokens in a strip above and the picks glowing."></td>
    <td width="50%"><img src="docs/screenshots/dido-cards.webp" alt="The DiDo home in cards view: tokens grouped by what to do now, such as at their entry or at support, each card with its score, price and a bar showing where the price sits between buy zone and sell level."></td>
  </tr>
  <tr>
    <td align="center"><b>The field.</b> Every token the board has read, as one drifting field. The picks glow; trending tokens run along the top.</td>
    <td align="center"><b>Cards.</b> The same read as a list, sorted by what to do now: at their entry, at support, running hot.</td>
  </tr>
</table>

- **Discover.** Trending tokens, what the groups are calling, and the picks the
  analysis considers worth a look right now, across every supported chain.
- **Who holds it.** The live holder map is the ground of the token page. Every
  holder is a bubble sized by its share of supply, wallets that move together are
  drawn as a group, and insiders, snipers and fresh wallets are marked.
- **The plan.** A score out of 100, a short-term and a long-term entry and
  target zone drawn on the chart, and the reasons behind the number.
- **Trade from the same screen.** Buy and Sell sit under the price, with amounts
  in dollars or in the coin.
- **Search anything.** Press `/` and paste a ticker, a contract, or a wallet.
  Everything you open is kept under *Opened lately*, and `s` puts a token on
  your watchlist.

### On your phone

DiDo works on a phone in the browser, and **[DiDo Mobile](https://github.com/bambini-tech/dido-mobile)**
is the native Android app for the Solana Seeker.

<p align="center">
  <img src="docs/screenshots/dido-mobile-home.webp" width="260" alt="DiDo on a phone: the search bar and trending strip on top, the field of tokens below.">
  &nbsp;&nbsp;
  <img src="docs/screenshots/dido-mobile-token.webp" width="260" alt="A scanned token on a phone: the holder map fills the screen, with the chart and trades as sheets at the bottom and Buy and Sell under them.">
</p>
<p align="center"><sub>Left: the home. Right: a scanned token opens on its holder map, with the chart as a sheet you pull up.</sub></p>

## Build with DigitalDon

The same analysis is available to your own software in three ways.

| You want to | Use | Start here |
|---|---|---|
| Show the analysis or the holder map on your website | **Widget**: one script tag, free, no key | [`docs/using/widget.md`](docs/using/widget.md) · [examples](examples/widget/) |
| Pull the analysis as JSON from your backend | **REST API**: pay per call in USDC over x402, no account | [`docs/using/api.md`](docs/using/api.md) · [`api/openapi.json`](api/openapi.json) · [examples](examples/api/) |
| Let an AI agent call it on its own | **MCP server** at `https://api.digitaldon.net/mcp` | [`docs/using/mcp.md`](docs/using/mcp.md) · [examples](examples/mcp/) |

**Widget.** Paste one script tag and the card runs on load. It is free, needs
no key and has no rate limit on embedding. It runs in a sandboxed iframe on our
origin, reads nothing from your page and sets no cookies.

```html
<script async src="https://widget.digitaldon.net/embed.js"
        data-chain="solana"
        data-address="EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"
        data-theme="dark"></script>
```

See it live at [widget.digitaldon.net/demo](https://widget.digitaldon.net/demo).

**REST API.** There is no account and no API key. A call is paid in USDC on Base
or Solana over [x402](https://github.com/x402-foundation/x402), and the first
`basic` call per IP per UTC day is free so you can see a real response first.
You only pay for a complete answer.

```bash
curl -X POST https://api.digitaldon.net/v1/analyze \
  -H 'Content-Type: application/json' \
  -d '{"token": "BONK", "chain": "auto", "depth": "basic"}'
```

**MCP server.** Register `https://api.digitaldon.net/mcp` once and your agent
decides when to analyze a token. It is stateless, has two tools
(`analyze_token` and the free `get_pricing`), and the payment happens inside the
tool call. The server is also listed in the MCP registry as
[`net.digitaldon/analysis`](server.json).

**Building with a coding assistant?** Point it at this repository and tell it to
read [`AGENTS.md`](AGENTS.md) first. That file holds the endpoints, rules and
pitfalls in one place, and [`llms.txt`](llms.txt) is the short index.

| Endpoint | URL |
|---|---|
| Widget loader | `https://widget.digitaldon.net/embed.js` |
| Analysis API | `https://api.digitaldon.net/v1/analyze` |
| API contract (OpenAPI 3.1) | `https://api.digitaldon.net/v1/openapi.json` (snapshot: [`api/openapi.json`](api/openapi.json)) |
| MCP server | `https://api.digitaldon.net/mcp` |
| Health | `https://api.digitaldon.net/health` |

## Supported chains

Ten chains are live. Search works on all of them, and a contract address resolves
to the chain where the pair actually exists.

| | Chains |
|---|---|
| **Always on** | Solana · Ethereum · Base |
| **Also on** | BSC · Robinhood Chain · Arbitrum · Mantle · Arc · Quai Network · Elysium |

Chart and score work wherever a pool has candle history. Holder analysis is
deepest on Solana, Ethereum and Base, and the page for each chain says which
signals are available and which are left out rather than shown as zero. Details
are in [`docs/start/chains.md`](docs/start/chains.md). Tokenized stocks from
xStocks and Robinhood are covered too, see [`docs/start/stocks.md`](docs/start/stocks.md).

## How the analysis works

- **A score from 0 to 100,** weighted by how old the token is. A three-day-old
  memecoin and a two-year-old blue chip do not deserve the same treatment.
- **Two trade plans.** A short-term one (days) and a long-term one (weeks), each
  with an entry zone and a take-profit zone. When there is no honest setup, it
  says so instead of inventing one.
- **An on-chain reality check.** Liquidity against market cap, FDV overhang and
  buy and sell pressure: the things that decide whether the chart matters at all.
- **Holder intelligence.** Who holds the token, which wallets are connected, and
  whether the same funder paid for a dozen of them right before launch.
- **Social sentiment** (optional). Whether the project's X account is real or
  three weeks old with bought followers.
- **In groups,** the Telegram bot adds auto-scan of pasted contracts, PNL cards
  and a leaderboard of the group's callers by how their calls actually performed.

Every part is documented: [how the score works](docs/engine/score.md) ·
[zones](docs/engine/zones.md) · [on-chain read](docs/engine/onchain.md) ·
[token profiles](docs/engine/profiles.md) · [holder analysis](docs/using/holder-analysis.md) ·
[FAQ](docs/faq.md). New here? Start with the [quickstart](docs/start/quickstart.md).

## What's in here

```
AGENTS.md          integration guide for developers and coding models
llms.txt           short index of this repository for language models
docs/              the full user documentation (also at digitaldon.gitbook.io)
examples/          copy-paste integrations: widget, API, MCP
api/openapi.json   the live API contract, refreshed from production
changelog/         one changelog per component, same versions as our releases
versions.json      the current version of every component
server.json        our MCP registry entry
```

## Versions and releases

DigitalDon ships as independently versioned components. Each has its own
changelog here and its own tag prefix, and every release is published as a
GitHub Release in this repository. The current version of each is always in
[`versions.json`](versions.json).

| Component | Changelog | Tags |
|---|---|---|
| Telegram bot and API | [`changelog/bot.md`](changelog/bot.md) | `bot/vX.Y.Z` |
| Web Analyzer | [`changelog/webapp.md`](changelog/webapp.md) | `webapp/vX.Y.Z` |
| Website | [`changelog/website.md`](changelog/website.md) | `site/vX.Y.Z` |
| Widget | [`changelog/widget.md`](changelog/widget.md) | `widget/vX.Y.Z` |
| DiDo terminal | [`changelog/dido.md`](changelog/dido.md) | `dido/vX.Y.Z` |
| DiDo backend | [`changelog/dido-backend.md`](changelog/dido-backend.md) | `dido-backend/vX.Y.Z` |

Two further numbers in [`versions.json`](versions.json) matter to integrators:

- **`engine_version`**: the analysis contract. When it moves, scores for the
  same input may change. Every API response and widget result carries it.
- **`api_schema_version`**: the shape of the API response. Parse against it.

## Contributing and support

This repository is published from our release pipeline, so pull requests cannot
be merged here. **Issues are welcome**: open one for integration questions, bugs
or ideas, or reach us through [digitaldon.net](https://digitaldon.net).

## Disclaimer

Nothing DigitalDon produces is financial advice. It is a tool that reads charts
and chain data faster than you can, and it has no idea what is about to be
announced on X. Always do your own research. The full text is in
[`docs/disclaimer.md`](docs/disclaimer.md).

---

<p align="center"><sub>A <a href="https://digitaldon.net">DigitalDon</a> project · <a href="https://dido.surf">DiDo</a> · <a href="https://analyzer.digitaldon.net">Web Analyzer</a> · <a href="https://t.me/DigitalDonAnalyzeBot">Telegram</a> · <a href="https://zuum.digitaldon.net">ZUUM</a></sub></p>
