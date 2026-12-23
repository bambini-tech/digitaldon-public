# Changelog — Website

Tags: `site/vX.Y.Z`. Versioned independently of the other components; see `versions.json` for the current set.
Each release lists what changed for users and integrators.

## [2.7.0] - 2026-12-23

- Ink is listed as the tenth supported chain.

## [2.6.1] - 2026-12-19

- The ZUUM post's recordings are recorded again in high quality: sharp
  text and smooth movement, without the blocky artifacts.

## [2.6.0] - 2026-12-19

- The ZUUM post links the narrated walkthrough video, with the ZUUM
  features explained in our own words.

## [2.5.2] - 2026-12-19

- The blog's recordings play smoothly, and the cards around them no longer
  flicker.

## [2.5.1] - 2026-12-18

- The blog's posts are laid out more evenly: cards, code, quotes and the
  closing section line up at one width, with even spacing between them.

## [2.5.0] - 2026-12-18

- Four new posts on blog.digitaldon.net, each dated to the release it
  tells: DiDo opening to everyone (10 December), DiDo's first build (18
  September), the widget (6 September) and the Web Analyzer's first
  release (5 July).
- Every post now ends with links to the other build notes, and the front
  page lists them all.

## [2.4.0] - 2026-12-18

- New: blog.digitaldon.net, DigitalDon's build notes. The first post shows
  how ZUUM opens any Solana candle and names the wallets that moved it, and
  how it was built, with live recordings and animated diagrams.
- The link hub links the blog under "for builders".

## [2.3.9] - 2026-12-10

- digitaldon.net can no longer be shown inside another site's frame, and
  browsers keep to HTTPS for it.

## [2.3.8] - 2026-12-09

- The link hub's DiDo card no longer mentions the holder beta.

## [2.3.7] - 2026-12-07

- Internal hardening of how the site and the link hub are served.

## [2.3.6] - 2026-12-04

- The site now serves only its own pages, not internal project files.

## [2.3.5] - 2026-12-04

- Internal cleanup only; the page looks and works the same.

## [2.3.4] - 2026-12-03

- Fixed the builder-verification file, which did not load on digitaldon.net.

## [2.3.3] - 2026-12-03

- Fixed the builder-verification file, which did not load on digitaldon.net.

## [2.3.2] - 2026-12-03

- Fixed the builder-verification file, which did not load on digitaldon.net.

## [2.3.1] - 2026-12-03

- digitaldon.net can now be verified by Sigil Vault's builder verification.

## [2.3.0] - 2026-11-27

- New: **hub.digitaldon.net**, every official DigitalDon link on one page:
  DiDo, the website, the Web Analyzer, the Telegram bot, $DON, the builder
  docs and the community.
- The page shows the live $DON price and copies the official contract
  address in one tap.

## [2.2.0] - 2026-11-09

- Elysium is now listed among the supported chains.

## [2.1.0] - 2026-10-10

- The site footer now shows our live HEY Research Lab builder badge: whether
  we are shipping, when we last shipped, and our Verified Builder status. It
  links to HEY's page on DigitalDon.

## [2.0.6] - 2026-09-29

- A link to the website now previews with the site's own hero on its water.

## [2.0.5] - 2026-09-29

- The menu's two buttons are the same size, with even spacing, on every
  screen.

## [2.0.4] - 2026-09-29

- **The background now reacts to your mouse or finger**: the lines bend
  around it and ripple when you move quickly or tap, and it looks sharp on
  every screen while using less power than before.
- Day mode is remembered again between visits.

## [2.0.3] - 2026-09-28

- **Cleaner on phones**: no dark strip while scrolling, tidier pipeline
  icons, and a roomier chain list.

## [2.0.2] - 2026-09-28

- The $DON price ticker links to the chart with a neutral label.

## [2.0.1] - 2026-09-28

- **Analyze opens the Web Analyzer in a new tab** and only when you press
  the button; the site stays open beside it.

## [2.0.0] - 2026-09-28

- **The site has a new look**: a living ground of light behind the page and
  glass panels on top of it, in day and night.
- **Paste a contract straight into the homepage.** The search bar in the hero
  opens the Web Analyzer with your token already scanned.
- **The menu folds as you scroll** into a small bubble that names the section
  you are reading, and opens again when you hover or tap it.

## [1.27.0] - 2026-09-28

- **Links to digitaldon.net now show a preview card** on X, Telegram, Discord
  and other apps.

## [1.26.0] - 2026-09-24

- **The footer links to our public GitHub repository**, next to X and
  Telegram: integration guides for the widget and the API, examples and the
  changelog of every DigitalDon product.

## [1.25.0] - 2026-09-19

- **New section: wallet scans.** A fifth section, between holder intelligence
  and chains, shows the other half of the product: six chain probes answer
  across the top, holdings on three chains fill a single strip sized by share,
  and the merged positions are listed below, ranked across chains.
- The figures in the illustration come from a real scan, and the chains shown
  are exactly the ones the wallet scan covers.
- A `wallets` link joins the navigation; chains, agents and widget move up one
  number.
- The navigation switches to its compact layout below 920px instead of 800px,
  so the link row is no longer clipped on mid-sized screens.

## [1.24.0] - 2026-09-14

- **Arc joins the supported-chains strip** as an eighth tile, in the same
  monochrome style as the others. The chain counter, page description, hero
  line and footer now list eight chains.
- The chain strip no longer leaves a single tile alone on its own row. It
  shows eight across on wide screens, two rows of four from phone to laptop
  width, and 3+3+2 on the narrowest phones.
- Chain names under the coins tighten slightly on small screens so four coins
  fit per row.

## [1.23.0] - 2026-09-12

- **The navigation is now a bar across the top of the page** instead of a pill
  floating over it, matching the Web Analyzer. The $DON ticker and the
  day/night toggle sit in the bar, left and right of the links.
- The hero fills the screen below the bar, and jumping to a section no longer
  lands its heading underneath the bar.

## [1.22.0] - 2026-09-06

- **New section: for websites.** The embeddable widget now has its own
  section, with the one-line snippet for a token page and for a general search
  box, the calls a single-page app needs, and cards on the two tools, the
  self-sizing frame and the price (free).
- A `widget` link joins the navigation, and two buttons lead to the widget
  docs and to the live demo at widget.digitaldon.net.
- The plain-text summary the site offers to AI assistants now describes the
  widget too, with the snippet and the docs link.

## [1.21.1] - 2026-09-04

- The page description shown in search results and link previews no longer
  says the product lives only in Telegram. It now reads "in Telegram, in the
  browser, or by your agent" and still lists the supported chains.

## [1.21.0] - 2026-09-02

- **Two sections are withdrawn while their features are not live:** the X
  account-intelligence radar and the X reply bot, together with their
  navigation links and the X bot button in the closing panel.
- The remaining sections are renumbered 01 to 06 with no gap.
- The hero now lists holder distribution as a scored signal in place of social
  credibility, which the shipped score does not include.
- The `docs` link in the navigation is set apart from the in-page links and
  marked with an arrow as opening in a new tab, with a matching hint for
  screen readers.

## [1.20.0] - 2026-09-02

- The agent price table now marks the holders depth as Solana only, since that
  is where the API offers it. The summary for AI assistants says the same.

## [1.19.0] - 2026-09-02

- **The for agents section is live**, with its navigation link: the REST
  endpoint and the MCP tool server, priced per call.
- The MCP panel now includes copy-paste setup: a one-line command for Claude
  Code, the configuration snippet for Cursor, Windsurf and VS Code, and a copy
  button on the endpoint address.
- The page now states that the first call each day is free, so an agent can
  see the output before any payment. A plain-text summary for AI assistants,
  with endpoints, tools, prices and doc links, is published at the site root.
- The price table no longer lists prices for the social and full depths, which
  are not yet available; both now read `soon`.

## [1.18.0] - 2026-09-01

- **Mantle joins the supported-chains strip** as a seventh tile, in the same
  monochrome style as the others and legible in both themes.
- The chain counter reads 7 chains, and the page description, hero line and
  footer name Mantle.

## [1.17.1] - 2026-08-31

- The scrolling ticker in the hero runs continuously again. A markup error
  made part of it drift during each cycle, opening a gap that snapped shut at
  the restart.

## [1.17.0] - 2026-08-29

- **Arbitrum joins the supported-chains strip** as a sixth tile, in the same
  monochrome style as the others. On phones the strip now wraps into two rows
  of three.
- The chain counter reads 6 chains, and the page description, hero line and
  footer name Arbitrum.

## [1.16.0] - 2026-08-29

- **The $DON price ticker and the copy-address chip are back**, now for the
  official token on Robinhood Chain. The ticker links to the official pool
  from the moment the page loads, before the price arrives.
- A Telegram icon in the footer, next to the X mark, links to the official
  community.

## [1.15.0] - 2026-08-26

- The $DON price ticker and the copy-address chip in the footer are removed
  ahead of the token's relaunch, so the site shows no address or price for it
  for now.
- The for agents section is taken off the page until launch.
- Fixed the logo in the navigation collapsing into a thin sliver on screens
  narrower than about 1500px. It now stays square at every width, in both
  themes.

## [1.14.0] - 2026-08-24

- **New section: for agents.** DigitalDon now answers machines as well as
  people: a REST endpoint and an MCP tool server, paid per call in USDC over
  x402. A matching link joins the navigation.
- The section shows the request-then-pay exchange and the MCP tool list in two
  terminal panels, a price table by analysis depth, and notes on billing:
  payment is checked before the analysis runs, settled only after it succeeds,
  and an incomplete answer is never charged. Links lead to the docs.
- The terminal panels scroll inside themselves on phones instead of widening
  the whole page.

## [1.13.1] - 2026-08-24

- The X links in the navigation and the closing panel now read `x bot` instead
  of `on x`, so they no longer look like a link to our X profile. The section
  heading was renamed to match.

## [1.13.0] - 2026-08-24

- **The X section now shows the real scan card the bot posts:** header, token
  name and ticker, market cap, liquidity and volume, the thesis, both time
  horizons with entry and target zones, a price chart and the score gauge. It
  stays white on near-black in both themes, as it appears on X.
- A short three-step row (someone posts a call, you reply to the bot, the card
  arrives) replaces the longer thread mock-up.
- The section animates once on scroll: steps appear one by one, the card
  lands, the gauge sweeps up and the price line draws. Reduced-motion settings
  skip the animation.
- Fixed the card overflowing its panel on phones. It now scales to the space
  available; on narrow screens the score becomes a strip along the bottom and
  the chart is hidden.

## [1.12.0] - 2026-08-24

- **New section: the X bot.** A recreated thread shows someone replying to the
  bot with a contract address and the bot answering with a scan card. It is
  built in the page, so it follows the day/night theme.
- An `on x` link in the navigation and an `on x` button in the closing panel,
  next to the Telegram bot and the web app. The chains section is renumbered
  to 07.

## [1.11.1] - 2026-08-13

- Fixed the `docs` links in the navigation and the closing panel, which led to
  a dead address. Both now open digitaldon.gitbook.io.

## [1.11.0] - 2026-08-11

- A `docs` link in the navigation opens the documentation in a new tab.
- A `docs` button in the closing panel, next to `telegram bot` and `web app`,
  keeps the documentation reachable on phones, where the navigation links are
  hidden. The button row wraps on narrow screens.

## [1.10.0] - 2026-08-11

- **The official $DON token appears on the site.** A price pill in the
  top-left corner shows the symbol and the USD price, refreshed every minute
  while the tab is visible, and opens the token's market page when clicked. It
  quotes the deepest pool and keeps the last good price if an update fails.
- The price pill gives up its price, then hides, as space runs out, so it
  never overlaps the navigation.
- A click-to-copy contract address chip in the footer copies the full address,
  shortens it on small screens, confirms in place and announces the result to
  screen readers.

## [1.9.1] - 2026-08-03

_Internal changes only; no public notes for this release._

## [1.9.0] - 2026-08-03

_Internal changes only; no public notes for this release._

## [1.8.1] - 2026-07-29

_Internal changes only; no public notes for this release._

## [1.8.0] - 2026-07-28

- **The chains section is rebuilt.** Each chain sits on a raised round coin
  like the cards elsewhere on the page, with logos about 25% larger.
- The coins rise in one by one on scroll, then a highlight moves along the
  row, one chain at a time with a ring pulsing off it. The loop runs only
  while the row is on screen.
- A blinking "live on 5 chains" marker and a closing "one command, same
  engine, same score" line frame the row, and the heading and spacing now
  match the other sections.

## [1.7.0] - 2026-07-28

- **New section: holder intelligence.** It shows a bubble map of the top
  wallets, a stat strip (holders, top 10, largest), a legend, and a readout
  with the clustered-supply figure, the connected clusters and the launch
  signals the scan looks for.
- The map assembles itself on scroll: wallets drop in, move into their
  clusters and funding links draw last, then the clusters drift gently. It
  uses the same encoding as the Web Analyzer's holder map.
- A `holders` link joins the navigation, and the later sections are
  renumbered.

## [1.6.4] - 2026-07-23

- The favicon figure is sized to fill the black circle right up to its edge
  without clipping.

## [1.6.3] - 2026-07-23

- The figure inside the black-circle favicon is slightly smaller, for a more
  balanced margin.

## [1.6.2] - 2026-07-23

- The figure inside the black-circle favicon is larger, so it reads more
  clearly in the browser tab.

## [1.6.1] - 2026-07-23

- The favicon is now a white DigitalDon figure on a black circle, so it stays
  visible on both light and dark browser tabs.

## [1.6.0] - 2026-07-16

- The chains section now opens with a short paragraph on DigitalDon's aim of
  delivering in-depth, reliable data across all major blockchains.

## [1.5.0] - 2026-07-16

- The closing "start trading smarter today." panel gains a `web app` button
  next to the Telegram button, which is renamed `telegram bot`.
- The `web app` link in the header now opens the Web Analyzer at
  analyzer.digitaldon.net in a new tab.

## [1.4.1] - 2026-07-16

- Fixed the `chains` link in the navigation scrolling the section underneath
  the navigation bar. It now lands in view like every other section.

## [1.4.0] - 2026-07-16

- A section was removed and the rest renumbered: x-intelligence is now 04 and
  chains is 05.
- A `chains` link in the navigation jumps straight to the supported-chains
  strip.

## [1.3.0] - 2026-07-16

- **The score gauge now matches the Web Analyzer's dial:** a semicircle of
  tick marks that light up to the score, replacing the needle and coloured
  zones. The ticks brighten one by one as the number counts up, and
  reduced-motion settings are respected.
- Fixed the gauge's screen-reader label, which described the demo score of 58
  as neutral instead of in the bullish accumulation zone.

## [1.2.0] - 2026-07-16

- **BNB Chain and Robinhood Chain join the supported-chains strip**, with
  their logos, next to Solana, Ethereum and Base.
- The page description, hero line and footer now list all five chains.

## [1.1.0] - 2026-07-13

- A `web app` button in the header links to the Web Analyzer, next to the
  Telegram button, which is renamed `telegram bot`.
- The browser tab now reads "DigitalDon - DeFi Intel" with a new logo favicon,
  and the footer brand is written "DigitalDon".

## [1.0.0] - 2026-07-05

- **First production version of the landing page:** a monochrome ink-on-paper
  design with a day/night toggle, a floating navigation pill, a dot-grid
  backdrop and animated data graphics in the hero.
