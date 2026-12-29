# Changelog — Telegram bot and API

Tags: `bot/vX.Y.Z`. Versioned independently of the other components; see `versions.json` for the current set.
Each release lists what changed for users and integrators.

## [2.178.0] - 2026-12-29

- Share cards made in the Web Analyzer and DiDo can now show the token's logo.

## [2.177.0] - 2026-12-26

- On EVM chains, three or more holders funded from the same exchange within a minute, each with the same uneven amount, can now show as one cluster. Sharing an exchange alone is still no link.
- Solana wallets seen trading through Pump's Terminal (formerly Padre) are tagged, like Fomo wallets.
- Terminal's own payouts to its users no longer count as a link between wallets.

## [2.176.2] - 2026-12-26

- Internal changes only.

## [2.176.1] - 2026-12-26

- Internal changes only.

## [2.176.0] - 2026-12-26

- Wallets that one and the same wallet funded through a bridging service can
  now be shown as a cluster, even when the money arrived at different times and
  from different addresses.
- Wallets that merely used the same service at the same moment are no longer
  grouped when the map can tell that different people paid.

## [2.175.0] - 2026-12-26

- Internal changes only.

## [2.174.0] - 2026-12-26

- Internal changes only.

## [2.173.1] - 2026-12-26

- The Fomo tag on EVM chains now shows up reliably on busy tokens, where it
  could be missing before.

## [2.173.0] - 2026-12-26

- Holder maps no longer group wallets only because they trade through the same
  app or cross-chain service, so clusters and bubble risk are more accurate.
- The web holder maps can mark wallets seen trading through Fomo, on Solana and
  EVM chains.

## [2.172.2] - 2026-12-25

- Scans of very active wallets put far less load on the bot, with the same
  results.

## [2.172.1] - 2026-12-25

- Holder maps find more links between wallets on chains whose explorer is
  still catching up, Robinhood Chain above all.
- A wallet's profit and loss no longer misses sales the explorer had already
  listed, and says so when some may still be missing.
- An outage on one chain no longer slows scans on the others.

## [2.172.0] - 2026-12-25

- Internal changes only.

## [2.171.0] - 2026-12-25

- Internal changes only.

## [2.170.0] - 2026-12-23

- Ink is supported in Telegram: scans, scores, trade levels, holder maps and
  wallet scans.
- The API and the MCP tools take Ink tokens too (`chain: "ink"`).

## [2.169.2] - 2026-12-19

- Wallet scans and DiDo's portfolio count USDC (and the other official
  stablecoins) held on Solana again; they were missing from the total.

## [2.169.1] - 2026-12-10

- NFT pictures in wallet scans load more reliably under load, and a broken
  or hostile image can no longer slow the bot down.

## [2.169.0] - 2026-12-08

- Holder maps for the Solana tokens on DiDo's discovery board are now
  prepared ahead of time too, so they open at once.

## [2.168.0] - 2026-12-08

- A wallet opened from a token's holder map always shows its holding of
  that token, even in wallets that hold thousands of tokens.

## [2.167.2] - 2026-12-07

- The entry board names a token by its pool's own symbol.

## [2.167.1] - 2026-12-04

- Token names in the scan card are shown as plain text, always.
- Internal hardening of the bot's public data routes.

## [2.167.0] - 2026-12-04

- The X reply bot is retired: tagging the account on X no longer answers
  with a scan card. Telegram, the Web Analyzer and the widget are unchanged.
- The usage statistics no longer list X as a separate source.

## [2.166.1] - 2026-12-04

- Tokens bought through DiDo show their entry price and PnL in wallet scans
  again; since late November they had read "entry unknown".

## [2.166.0] - 2026-12-03

- Faster holder maps for EVM tokens when many people are mapping at once:
  EVM maps no longer wait behind Solana ones.
- Holder maps for the EVM tokens on DiDo's discovery board are prepared
  ahead of time, so they open at once instead of building while you wait.

## [2.165.0] - 2026-12-01

- Busy days no longer slow down people's scans: the bot's own background
  channels now give way to people on the paid market-data lane.
- DiDo's discovery board refreshes every 90 minutes instead of every two
  hours.

## [2.164.0] - 2026-11-28

- Liquidity now means the pool's real side: the dollar value of the ETH,
  SOL or stablecoin a seller is actually paid in, not the token's own side
  added to it. Balanced pools show about half the figure pool listings
  show; pools that are mostly the token itself show far less.
- The liquidity verdict on scan cards is judged on that real side, and a
  pool with nothing on its real side is called critical.
- `/v1/analyze` reports both: `liquidity_usd` (real side) and the new
  `liquidity_total_usd` (both sides), plus `liquidity_estimated` when a
  pool gave no usable split and the real side is an estimate (shown as
  "~" on cards), `liquidity_quote_symbol` and a ready-made
  `liquidity_label`.
- Every liquidity figure reads like "$9.7K WETH · $21.9K pool": what
  sellers can actually be paid in, then the pool total exactly as pool
  listings show it, so the two can be matched.
- A token's main pool, the one its card, chart and verdict are read from,
  is now the pool with the most real liquidity, not the one whose listed
  total is padded with the token itself.
- DiDo's discovery board measures pools the same way, and lets smaller
  pools in when their real side is solid.

## [2.163.0] - 2026-11-28

- Holder maps on EVM chains name the holders the chain's explorer knows: an
  ENS name, a known fund or service, a multisig. Hover a bubble or open a
  wallet to see the name and where it comes from.

## [2.162.0] - 2026-11-28

- New for EVM tokens: what a token's contract says about itself (source
  published or not, upgradeable or not, which owner functions it has) and
  who deployed it (wallet age, how many contracts it deployed before), read
  from the chain's explorer.

## [2.161.1] - 2026-11-27

- A token with a fake pool (quoted in a thin coin with an inflated price, so it
  lists a huge but worthless liquidity) no longer shows that pool's price and
  market cap: the scan reads the pool its real trading agrees on.

## [2.161.0] - 2026-11-24

- Wallet scans now say how each token reached the wallet: bought or
  swapped by the wallet itself, or handed to it unasked, the way most scam
  tokens arrive. Apps built on the scan can keep those out of a wallet's
  totals.

## [2.160.3] - 2026-11-23

- A wallet scan that could not read a network reads it again on the next
  look instead of showing it as not scanned for minutes.

## [2.160.2] - 2026-11-23

- In a wallet scan, SOL now shows Solana's own logo, and the biggest
  holdings show their current logo.

## [2.160.1] - 2026-11-22

- Solana wallets with a long history are read faster.

## [2.160.0] - 2026-11-22

- The wallet scan reads Solana wallets too: holdings, value, NFTs, entries and
  PnL, with the same spam filters as on EVM chains.
- An EVM and a Solana wallet can be read as one portfolio: one total, one
  list of holdings sorted by value.

## [2.159.0] - 2026-11-18

- The entry board now remembers what it showed over the last day, so DiDo
  can tell you what came and went on it while you were away.

## [2.158.1] - 2026-11-18

- Wallet scans on Arc list USDC once, as the network coin, instead of twice,
  and the wallet's total no longer counts it twice.

## [2.158.0] - 2026-11-17

- Wallet scans show the entry price and profit or loss of tokens bought
  through DiDo and other routed swaps, cross-chain buys included, without
  signing in.

## [2.157.0] - 2026-11-17

- Wallet scans use a second block explorer for Base, Ethereum and Arbitrum,
  so a recent purchase shows even when the first explorer has not recorded
  it yet.

## [2.156.1] - 2026-11-17

- A token bought on Base now shows up in a wallet scan even when the block
  explorer's own record of the wallet is missing it.

## [2.156.0] - 2026-11-17

- Wallet scans hide tokens that were airdropped unasked to many wallets at
  once, or that advertise themselves as an airdrop, and say how many they
  left out.
- A token bought moments ago now shows up in a wallet scan even when the
  block explorer has not caught up with it yet.
- The Global Dollar (USDG) on Robinhood Chain shows its own logo.

## [2.155.0] - 2026-11-17

- Holder maps on Base, Ethereum and Robinhood Chain tokens finish much faster
  when a data provider is slow, instead of waiting it out on every wallet.
- Opening a token's holder analysis no longer fails with "could not reach the
  holder intelligence service" while other people are mapping tokens.

## [2.154.0] - 2026-11-16

- DiDo's home picks are refreshed every 2 hours instead of every 4, and each
  refresh looks at a fuller list of trending and high-volume tokens.

## [2.153.0] - 2026-11-14

- Wallet scans hide airdropped copies of well-known tokens (fake dollar
  stablecoins, fake stock tokens) and say how many they hid.

## [2.152.0] - 2026-11-13

- Holder analysis stays fast when a data provider cannot be reached, instead
  of waiting on it for every call.

## [2.151.0] - 2026-11-12

- Token security on Robinhood Chain, Base and Ethereum no longer flags
  tokens as able to mint or freeze when they cannot; those checks now come
  from the token's own contract flags.
- A pool that takes its own fee on every trade (a launchpad hook) now shows
  that fee beside the token's tax.

## [2.150.0] - 2026-11-09

- Holder analysis: Wallet Quality now rates each top holder by what the
  wallet holds outside the token you scanned (its SOL, ETH or BNB and its
  other valuable tokens). Before, it counted the position in the scanned token
  itself, so most cards showed every top holder as a whale.

## [2.149.0] - 2026-11-09

- Internal reliability work on token security facts and holder maps.

## [2.148.0] - 2026-11-09

- Internal reliability work on token security facts and holder maps.

## [2.147.0] - 2026-11-09

- New chain: Elysium. `/don`, group auto-scan, the API and MCP find and
  score Elysium tokens (tag ELY), with holder analysis: concentration,
  wallet quality, the launcher wallet and shared-funder clusters.
- Wallet scans do not cover Elysium yet.

## [2.146.0] - 2026-11-09

- Internal reliability work on token security facts and holder maps.

## [2.145.0] - 2026-11-09

- Fewer gaps in security facts and holder maps when a data provider limits
  us: the bot backs off faster and recovers without a burst.

## [2.144.1] - 2026-11-05

- Tokens that trade against another token (not SOL, ETH or a stablecoin)
  now get their real price and market cap, converted through the paired
  token, instead of a stale price from a nearly empty pool.
- For such tokens, liquidity and volume show as n/a, and the card names the
  token they trade against.

## [2.144.0] - 2026-11-05

- Holder maps on EVM chains finish faster, and the funding of every top-100
  holder is now traced, so smaller wallets can show up in clusters too.
- Wallet scans are a little faster, and very busy wallets get more of their
  history read for the profit and loss.

## [2.143.0] - 2026-10-30

- Internal tooling only: the operator can see what the bot stores and keep
  it lean as usage grows.

## [2.142.1] - 2026-10-30

- Quai holder clusters are more accurate: large fundings are now read
  correctly, and busy exchange-style wallets no longer join unrelated holders
  into one cluster.

## [2.142.0] - 2026-10-29

- Quai Network is supported: paste a Quai token's contract address to get
  the chart, score and holder analysis. `/v1/analyze` and the MCP tools
  accept `chain: quai`, which also lets a ticker find Quai tokens.
- Quai holder maps leave burn and system addresses out of the holder share
  and show the launcher wallet, shared-funder clusters, snipers and insiders.
  Quai wallets can be scanned.

## [2.141.0] - 2026-10-29

- Wallet scans no longer count fake airdrop tokens whose price has no real
  market behind it, or honeypot tokens that cannot be sold. They are left
  out of the total and listed by name as "not counted".
- Small and new tokens, memes included, are never left out for being small.

## [2.140.1] - 2026-10-28

- The bot uses less memory between scans, with the same cards and results.

## [2.140.0] - 2026-10-28

- The bot uses less memory, which keeps running costs down. It may restart
  for about 15 seconds at a quiet hour; messages sent meanwhile are answered
  right after.

## [2.139.0] - 2026-10-27

- Internal tooling only: the operator can now see how much memory the bot
  uses and where, to keep running costs down.

## [2.138.0] - 2026-10-13

- Holder maps open instantly when anyone looked at the same token recently,
  whether in Telegram, the analyzer, the widget or DiDo.
- After an update, DiDo shows the last holder map with its age instead of an
  empty field, while a fresh one loads.
- Several people on the same network no longer use up each other's holder
  lookups by opening tokens that were already analysed.

## [2.137.1] - 2026-10-12

- DiDo's start page recovers on its own within half an hour when a round
  of discovery cannot finish, instead of showing the last result for hours.

## [2.137.0] - 2026-10-12

- DiDo's home finds more candidates: discovery reads more of the market each
  round, including established tokens with deep pools and smaller projects
  on modest pools that were skipped before.
- Every board token is marked as an established project or a small one, by
  the liquidity of its main pool.
- Tokens are only picked for the board once their project has filled in its
  token profile and logo on DexScreener.

## [2.136.0] - 2026-10-11

- The entry board has a third list, "at support": tokens sitting at a
  support zone with a wide room to their sell level whose trend score is a
  little weaker. They are shown apart, with their score.
- The entry board can now show tokens even when their holder breakdown is
  unavailable, using a cautious estimate of how much the ten largest
  holders own; DiDo marks it "at most".

## [2.135.0] - 2026-10-11

- Holder maps now show every wallet of a connected group, including the
  ones ranked below the top holders, so a group's wallet list and its share
  always match. On large tokens those groups used to show only part of
  their wallets.
- `/v1/analyze` holder rows now carry `rank`. Group wallets ranked below
  the top list are included and marked `beyond`.

## [2.134.0] - 2026-10-11

- The start page's discovery looks first at tokens trading busier than
  their usual hour, and also shares a list of solid tokens that are running
  hot right now.
- Tokens whose trading does not look like a real market (almost no sells,
  far more traded than the pool can take, or a day carried by a handful of
  trades) are now left out, with the reason given.

## [2.133.0] - 2026-10-11

- Token safety facts (honeypot, mint, freeze, owner and tax, as each chain
  has them) now show, including the security strip at the top of DiDo,
  which had no data to show before.
- DiDo's entry board can now show tokens: its safety check could not complete
  before, and Solana tokens are checked for mint and freeze authority.
- The board looks at more established tokens, not only the newest launches.

## [2.132.1] - 2026-10-09

- The start page's discovery view no longer lists majors such as BTC or
  stablecoins among the tokens it checked.

## [2.132.0] - 2026-10-09

- The start page's entry picks now use the same buy line as your watchlist,
  and include tokens up to 15% above their entry zone in the "near their
  entry" row.

## [2.131.0] - 2026-10-08

- Groundwork for a new way to discover tokens sitting at their entry. Nothing
  changes for you yet.

## [2.130.0] - 2026-10-08

- EVM holder maps resolve funding for many more of the top holders, so more
  linked wallets show up as clusters, and cold EVM scans finish faster.
- EVM wallet scans return noticeably faster, and list up to 150 NFTs per
  chain instead of 50.
- Very active wallets now get a PnL: histories up to five times longer than
  before are read in full instead of being reported as too long to price.
- Base holder maps link wallets again: wallets whose lookups failed earlier
  are looked up afresh instead of being shown as unlinked.

## [2.129.0] - 2026-10-05

- Tokens that trade only in less common pairings, for example against a
  tokenized stock or another coin instead of SOL or a stablecoin, now get a
  full score, chart and trade plan. They used to stop at "not enough chart
  history" even after days of active trading.

## [2.128.0] - 2026-10-04

- The bot's group calls now feed a live board of the tokens most groups
  called in the last 24 hours (shown in DiDo). Only counts are shared,
  never which group or who called it.

## [2.127.0] - 2026-10-04

- Wallet scans show the holdings, totals and NFTs sooner: the card arrives
  first and the profit-and-loss figures fill in when they are ready, in the
  same message.

## [2.126.1] - 2026-10-04

- Holder cluster maps on EVM chains load much faster. A Robinhood token
  that took close to two minutes now maps in about ten seconds, and
  pass-through wallets are checked over their full recent history.

## [2.126.0] - 2026-10-03

- New: the terminal can tint its background in a token's own colours, read
  from the token's logo.

## [2.125.0] - 2026-10-03

- Holder maps report how far their cluster mapping has got while it runs.

## [2.124.0] - 2026-10-03

- Holder cluster maps on EVM tokens finish noticeably faster, and a scan
  that takes long is no longer started twice.

## [2.123.0] - 2026-09-29

- PnL cards, /don charts, holder maps and the X scan card have a new look
  that matches the website: glass panes over the site's water.
- The /don chart's score is now a plain "71/100 · strong entry" chip, and
  last price, support, resistance and the all-time high sit in a row under
  the chart.
- Link previews for a scan fill the whole preview, and a link with nothing
  to scan previews with the analyzer's own hero.

## [2.122.1] - 2026-09-28

- Pasting a token's contract address now always analyses that token. A token
  whose deepest pool pairs it against another token, such as a memecoin
  paired with a tokenized stock, used to get the other token's card.

## [2.122.0] - 2026-09-28

- **Scan links now preview as the scan.** Paste a link to a DigitalDon scan
  on X, Telegram, Discord, WhatsApp or Slack and it shows the score card:
  score, entry and target zones, chain and when it was scanned. Tapping it
  opens the full scan.

## [2.121.0] - 2026-09-22

- **Wallet scans list the wallet's NFTs**, grouped by collection with chain
  and amount. NFTs are never valued. Obvious spam NFTs are hidden and counted.
- `/wscan` gains an NFTs block with one line per collection.
- Wallet scans are noticeably faster, with the same output as before.

## [2.120.0] - 2026-09-20

- **Mantle wallet scans work.** A wallet's MNT and tokens on Mantle were
  previously reported as nothing found.
- On Mantle the scan shows balances without extra identity details (ENS,
  public tags). A chain whose history is too long to read is reported as
  not scanned rather than shown with a wrong number.

## [2.119.0] - 2026-09-20

- **A chain the wallet scan could not read is no longer reported as empty.**
  The card now says the chain was not scanned and that its holdings are
  missing from the total.
- A wallet found on none of the scanned chains shows an empty book again
  instead of an error.

## [2.118.0] - 2026-09-20

- Wallet scans show the official logos for gas coins (ETH, MNT, USDC on Arc)
  and for canonical stablecoins and wrapped tokens. Matching is by contract,
  so a token merely named USDT does not borrow Tether's mark.

## [2.117.0] - 2026-09-20

- Wallet scan holdings now carry each token's logo, so the Web Analyzer can
  show the token's own artwork.

## [2.116.0] - 2026-09-18

- **New `/wscan <wallet>` (alias `/walletscan`)**: the whole book of an EVM
  wallet across every chain we cover, with a cross-chain total, per-chain
  split, ranked holdings and an approximate cost basis. Spam is filtered.
- In a private chat, pasting a `0x` address that is not a token returns the
  wallet card instead of "no token found".
- Groups get a Wallet scans switch in `/setup` (off by default) so auto-scan
  can answer wallet addresses too.

## [2.115.0] - 2026-09-17

- Holder analysis on Arc now includes holder-to-holder transfer tracing and
  shared-distributor detection. While Arc is in its private mainnet phase
  this part may show as unmeasured; score and chart are unaffected.

## [2.114.0] - 2026-09-17

- **Holder analysis on Arc**: clustering, concentration, wallet quality,
  shared-funder groups and insiders now appear on Arc tokens.
- Sniper and bundle tags are not available on Arc yet. The paid
  `depth=holders` on the API remains Solana-only.

## [2.113.0] - 2026-09-16

- Tokens with 15 to 19 hourly candles now get a score card in Telegram
  (marked "limited data") instead of the no-TA card, matching what the Web
  Analyzer and widget already showed.

## [2.112.0] - 2026-09-16

- **Arc is a supported chain**: `/don`, group auto-scan, `/v1/analyze` and
  the MCP tool accept Arc tokens, and cards carry an `ARC` tag.
- Holder analysis is not available on Arc yet.
- Scans no longer fail when a token's deepest pool has no chart data; a
  sibling pool is used. Arc wallet values use USDC's dollar price.

## [2.111.0] - 2026-09-11

- **API schema 2.0.0**: every response carries `data.token.asset_class`
  (`crypto` or `stock`); `underlying` adds `dual_listed` and `market_status`.
  `data.token.stock` is removed.
- The OpenAPI document includes worked response examples and an `x-cache`
  block declaring cache lifetimes (a cache hit is still charged).
- Asking for holder depth on a tokenized stock now explains the refusal and
  is not charged. `social` and `full` are no longer listed as on sale.

## [2.110.0] - 2026-09-11

- **Tokenized stocks are scored as equities**: no launch-candle trimming,
  less weight on DEX swap counts and equity-sized zones. The horizons read
  *Swing (days)* and *Position (weeks)*.
- The on-chain block for a stock reports depth, volume and flow, and states
  that the supply is custodial. `/v1/analyze` adds an `analysis.stock` block.

## [2.109.0] - 2026-09-10

- The $DON bubble-risk grade now excludes project wallets one by one. A
  group mixing project wallets and outside wallets stays in the grade minus
  the project's share.

## [2.108.0] - 2026-09-09

- Three more $DON project wallets are declared (13 in total), and every
  project wallet is flagged individually, even outside a cluster.
- The bubble-map image marks project wallets with a double ring.

## [2.107.0] - 2026-09-08

- **$DON house policy**: on our own token the TA score is lifted by 8 points
  and floored at 50, and the short-term plan is withheld; long-term zones
  and indicators are unchanged.
- The project treasury group is labelled and left out of the bubble-risk
  grade. Every surface says so, and `/v1/analyze` adds an `analysis.native`
  block with the exact adjustments.

## [2.106.0] - 2026-09-08

_Internal changes only; no public notes for this release._

## [2.105.0] - 2026-09-08

_Internal changes only; no public notes for this release._

## [2.104.0] - 2026-09-07

- Holder data for the Web Analyzer's map now says why wallets were grouped
  (strong or weak evidence and the reason), plus first-activity and funding
  times and the launch time used by the funding replay.

## [2.103.0] - 2026-09-07

- **The holder card no longer sums "connected supply".** It shows how many
  separate groups there are and the largest one, e.g. `5 separate groups ·
  largest 4.7% (3 wallets)`.
- Wallets linked only through an unverified intermediary are grouped weakly
  at most.

## [2.102.0] - 2026-09-06

- The MCP `get_pricing` tool reports `free_calls_remaining_today` without
  spending a call.
- The server instructions state that only `basic` is ever free; every other
  depth is paid from the first call.

## [2.101.0] - 2026-09-06

- Holder analysis is available inside the embeddable widget.

## [2.100.2] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.100.1] - 2026-09-04

- An MCP payment placed in the wrong spot (outside `params._meta`) is now
  named in the error with where it belongs, and does not use up the free
  call.

## [2.100.0] - 2026-09-04

- **The free discovery call now works over MCP too**: one free `basic` call
  per day, shared with the HTTP API. The answer shows `charged: "$0"` and
  the remaining free calls.

## [2.99.7] - 2026-09-04

- A malformed MCP payment is no longer answered with "Payment required". The
  error names the missing or invalid field, e.g.
  `accepted.maxTimeoutSeconds: Field required`.

## [2.99.6] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.99.5] - 2026-09-04

- EVM holder analysis recognises high-volume routers and distributors as
  services, so they no longer join unrelated holders into large weak groups.

## [2.99.4] - 2026-09-04

- EVM holder clusters are more precise: weak links no longer merge into a
  strong group, so a strong cluster contains only strongly linked wallets.

## [2.99.3] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.99.2] - 2026-09-04

- Lockers and similar contracts no longer join a holder cluster just
  because they received the token from a clustered wallet.
- Shared routers no longer link the wallets that used them.

## [2.99.1] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.99.0] - 2026-09-04

- Holder transfer tracing on EVM tokens with a long history now reaches the
  whole history of the analysed holders.

## [2.98.2] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.98.1] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.98.0] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.97.2] - 2026-09-04

- Holders whose wallets are smart-contract accounts (common on Robinhood
  Chain) are no longer dropped from cluster detection.

## [2.97.1] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.97.0] - 2026-09-04

- EVM holder clusters now pick up links that appear after a wallet's first
  scan, such as a later top-up from a shared funder.

## [2.96.0] - 2026-09-04

- Contracts and deposit addresses no longer pull unrelated holders into a
  cluster, which removed some false groups on EVM tokens.
- Transfer tracing on long-lived EVM tokens no longer stops after the first
  slow response.

## [2.95.1] - 2026-09-04

- Holder clusters no longer disappear on EVM tokens where a holder's first
  funding was large.

## [2.95.0] - 2026-09-04

- **Holder analysis works on brand-new EVM tokens** that holder data does
  not cover yet: balances are rebuilt from the token's own on-chain transfers,
  so the cluster map is drawn from the first minutes of a token's life.

## [2.94.1] - 2026-09-04

_Internal changes only; no public notes for this release._

## [2.94.0] - 2026-09-04

- **EVM clusters reach further.** Wallets that passed the token on to
  holders are now checked like holders, and smaller holders are included, so
  clusters linked through a go-between are no longer split apart.

## [2.93.0] - 2026-09-04

- **New cluster link on EVM: "via intermediary".** Two holders that received
  the token through the same non-holder wallet are now joined in one cluster.

## [2.92.0] - 2026-09-04

- **New cluster link on EVM: "funded together".** Wallets funded by the same
  sender at nearly the same time now form a cluster, catching coordinated
  wallet setups that earlier maps showed as separate.

## [2.91.0] - 2026-09-04

- **Fixed:** EVM holder maps no longer show results computed by the previous
  engine, which left every wallet unlinked right after an update.
- A busy project wallet trading against the pool is no longer mistaken for the
  pool itself, so its links to other holders stay on the map.

## [2.90.0] - 2026-09-04

- **EVM holder analysis reads the token's transfer graph.** Clusters now form
  from direct token transfers, direct native transfers, a shared funder at any
  time and a shared token source; transfers are drawn as arrows on the map.
- **Snipers and bundles are measured on every EVM chain**, with launch% and
  now%. The cluster `reason` is now a list such as "token transfer · shared
  funder"; single-reason values are unchanged.

## [2.89.0] - 2026-09-04

- **API:** the OpenAPI document now carries tags (`crypto`, `analysis`,
  `onchain`, `x402`), a link to the API reference, and an absolute `servers`
  URL (`https://api.digitaldon.net`), so directories and crawlers can list it.

## [2.88.3] - 2026-09-04

- **API:** the x402 payment challenge names the endpoint itself
  (`/v1/analyze`) as the resource, without the caller's query string, so
  directories can register the GET form and payments bind to the endpoint.

## [2.88.2] - 2026-09-04

- **API:** the free routes (`/health`, `/openapi.json`, `/v1/openapi.json`)
  are marked as needing no payment in the spec, so directories stop reporting
  them as broken paid endpoints. The spec now carries a contact address.

## [2.88.1] - 2026-09-04

- **API:** the OpenAPI spec is also served at `/openapi.json`, where x402
  directories look for it, and every query parameter carries a working
  `example` so a crawler can reach the paywall.

## [2.88.0] - 2026-09-04

- **Tokenized stocks.** `/don TSLA`, a pasted ticker and `/v1/analyze`
  resolve a stock ticker to its official on-chain listings first; `/stocks`
  browses the catalogue. Cards show the issuer and US market hours.
- Tokenized stocks get no holder analysis: their supply sits with the issuer
  and custodians, which a cluster map would misread as whales.

## [2.87.0] - 2026-09-03

- **The API and MCP tool are listed in the x402 Bazaar**, the catalogue
  agents search for paid APIs, with `/v1/analyze` and `analyze_token`
  described in full.
- The MCP server is published to the official MCP registry.

## [2.86.0] - 2026-09-02

- **Opening `/mcp` in a browser** now explains what the endpoint is, with the
  `claude mcp add` line, the `mcpServers` JSON and a docs link (MCP clients
  still get `405`).
- A Solana payment that fails on our side now answers `503` saying so, rather
  than asking a funded caller to fund their wallet again.

## [2.85.1] - 2026-09-02

_Internal changes only; no public notes for this release._

## [2.85.0] - 2026-09-02

- **API:** `depth=holders` and `depth=full` are sold on Solana only for now.
  On another named chain the request is refused before payment; with
  `chain=auto` it fails with `holders_unsupported` and nothing is charged.
- `/don`, the Web Analyzer and holder analysis on EVM chains stay free.

## [2.84.0] - 2026-09-02

- **v4.fun channel:** a pinned runner that climbs well past its pinned
  multiple gets a fresh card posted and pinned in its place, so the board of
  runners stays current.

## [2.83.1] - 2026-09-01

- **v4.fun channel:** milestone captions quote the same peak multiple the
  card shows, and the card's launch cap, multiple and ATH now agree.

## [2.83.0] - 2026-09-01

- **v4.fun channel:** multiples are measured from the price after the
  deployer's own buy in the deploy transaction, the first price an outside
  buyer could pay. Sniper and early moves still count.

## [2.82.0] - 2026-09-01

- **v4.fun channel:** milestone posts start at 3x instead of 2x, so a
  deployer's own buy alone rarely triggers one.

## [2.81.0] - 2026-09-01

- **v4.fun channel:** milestone posts reply to their launch post, so a
  ticker shared by two tokens is never ambiguous.
- The ticker on updates, milestones and card captions links to the token's
  chart page.

## [2.80.0] - 2026-09-01

- **Fixed:** `/pnl`, the leaderboard and the v4.fun channel missed a price
  spike in the first partial hour after a call; short windows are now read
  at minute resolution.
- v4.fun milestones are also claimed from each launch's price high, so a
  one-minute spike is not missed.

## [2.79.1] - 2026-09-01

_Internal changes only; no public notes for this release._

## [2.79.0] - 2026-09-01

- **v4.fun channel:** milestones are checked every minute instead of only
  at scheduled updates, so a quick run is announced while it happens.

## [2.78.0] - 2026-09-01

- **Mantle is a supported chain** (`MNT`): `/don`, group auto-scan, the
  picker, `/v1/analyze` (`chain: mnt`) and the MCP tool, with full chart and
  score. Holder analysis covers Mantle; sniper and bundle rows are not shown.

## [2.77.1] - 2026-08-31

- **API:** Solana USDC is offered again in every x402 payment challenge; for
  a short time only Base was quoted.

## [2.77.0] - 2026-08-30

- **v4.fun ecosystem channel**: every token deployed on v4.fun is announced,
  followed by scheduled updates, milestone posts from 2x, pinned runners and
  a daily recap. Losses are reported as plainly as runs.
- **Fixed:** a group upgraded to a supergroup keeps its `/pnl` and
  leaderboard history.

## [2.76.0] - 2026-08-29

- **Arbitrum One is a supported chain** (`ARB`): `/don`, group auto-scan,
  the API (`chain=arb`), the MCP server and holder analysis.
- Chain lists shown to users follow the chains actually enabled, and the bot
  card prints the same chain tag as the Web Analyzer (e.g. `RH`).

## [2.75.0] - 2026-08-28

- **Holder analysis on EVM chains looks at a wider set of top holders**, and
  a wallet whose funding could not be traced once is retried later instead of
  being left out of clusters for good.

## [2.74.0] - 2026-08-27

- **EVM holder clusters are more accurate**: wallets that were split by an
  address-format mismatch now join, and groups linked only by a chain's
  shared on-ramp are dropped instead of shown as weak clusters.
- Snipers and bundle rows are hidden rather than shown as 0% when not
  measured; fresh wallets and insiders are reported on more EVM chains.
- Cold holder scans on EVM chains are considerably faster.

## [2.73.1] - 2026-08-25

- **API:** a payment the facilitator rejects (e.g. insufficient funds) now
  answers `402 payment_required` with the reason and the accept list, instead
  of `503 payment_unavailable`. Our own outages still answer `503`.

## [2.73.0] - 2026-08-25

- **The free API trial is one call per day** (was three), at the cheapest
  depth.

## [2.72.1] - 2026-08-25

- **Fixed:** the age label for tokens 60 to 90 days old now reads
  `Established (60d+)` instead of `(>90d)`, on `/don`, the API and the X
  reply. Scores are unchanged.
- **API:** the x402 challenge now advertises an `https://` resource URL.

## [2.72.0] - 2026-08-24

- **The paid API and MCP tool accept real USDC payments on mainnet.**

## [2.71.0] - 2026-08-24

- **Fixed:** a failed token search no longer reports the token as
  nonexistent. `/don` says the search failed; `/v1/analyze` answers
  `internal` (502, retryable) instead of `token_not_found` (404).
- Contract-address lookups are more reliable. `GET /` on the API returns an
  index of the endpoints, and `/health` reports `service: "digitaldon-api"`.

## [2.70.0] - 2026-08-24

- **DigitalDon is callable by machines.** `POST /v1/analyze` returns the
  analysis as JSON (`depth=basic|holders|social|full`), `POST /mcp` serves it
  as an MCP tool, and the OpenAPI contract is at `/v1/openapi.json`.
- Paid per call in USDC over x402 on Base or Solana, with a small free trial.
  Payment settles only after a complete answer; incomplete depth is refused
  with `depth_undeliverable` and nothing is charged.

## [2.69.1] - 2026-08-23

- **X bot:** reply cards show the token's recent hourly price chart by
  default, in a wider column.

## [2.69.0] - 2026-08-23

- **X bot:** entry and target zones on the reply card are plain labelled
  rows again, with a graphic in its own column beside them.
- Cards are rendered at 3600x2025, so they stay sharp when opened full size.

## [2.68.0] - 2026-08-23

- **X bot:** the reply card no longer grades a token `STRONG / MIXED / WEAK`;
  it shows where price sits against the entry zone (`BELOW`, `AT`, `ABOVE
  ENTRY`) and labels the score `TA SCORE`. Score and zones are unchanged.
- The trade zones are drawn as a price scale, with a price sparkline behind.

## [2.67.0] - 2026-08-23

- **X bot:** the reply text is two short lines (token, chain, score) and the
  zones live only on the card, which is now rendered at 2400x1350 for
  sharper images. The card footer shows the bare domain.

## [2.66.1] - 2026-08-23

- **The X bot now answers mentions.** Replies with the scan card post reliably,
  and mentions arriving in a burst are no longer skipped.
- New and small X accounts are no longer ignored when they tag the bot.

## [2.66.0] - 2026-08-23

- **New: the X bot.** Tag it under any post on X with a contract address or a
  chart link and it replies with a DigitalDon scan card.
- It only replies where it was tagged, and the reply text carries no links;
  the analyzer address is printed on the card image.

## [2.65.0] - 2026-08-18

- `/don` no longer answers "No OHLCV data" for trading tokens whose deepest
  pool has no candle history; the chart falls back to the token's other pools.
- Liquidity, market cap, volume and price on the card still describe the
  deepest pool.

## [2.64.0] - 2026-08-17

_Internal changes only; no public notes for this release._

## [2.63.1] - 2026-08-17

_Internal changes only; no public notes for this release._

## [2.63.0] - 2026-08-17

- Scans and holder analysis respond faster: repeated requests reuse open
  connections instead of opening a new one each time.

## [2.62.1] - 2026-08-17

- **Fixed an occasional missing chart** on `/don` or the holder map when two
  cards were drawn at the same moment, e.g. in a busy group.
- EVM holder wallet quality (whale / mid / low) now uses the live native-coin
  price instead of a fixed one.

## [2.62.0] - 2026-08-16

- **The chart's all-time high is now the real all-time high.** It previously
  only looked back about six months; older peaks now show up as the ATH.

## [2.61.0] - 2026-08-16

_Internal changes only; no public notes for this release._

## [2.60.1] - 2026-08-15

_Internal changes only; no public notes for this release._

## [2.60.0] - 2026-08-15

_Internal changes only; no public notes for this release._

## [2.59.0] - 2026-08-15

_Internal changes only; no public notes for this release._

## [2.58.0] - 2026-08-14

- **Fresh launches is now reserved for the bot owner.** Group admins see three
  switches in `/setup`; minutes-old launches get no card in groups but are still
  recorded for `/pnl` and `/lb`.
- Groups that had the switch on were reset once. `/autoscan` for admins is now
  `on|off`.

## [2.57.0] - 2026-08-14

- **Fresh launches are tracked as calls** even when the group has their cards
  switched off, so `/pnl` and `/lb` can quote them later.
- A token with no reported market cap at first scan still gets a baseline; the
  first-scan market cap is filled in on the first `/pnl`.

## [2.56.0] - 2026-08-13

- **A Docs button** now sits on `/help`, the group setup menu, "How it works"
  and `/setup` in a DM, each linking straight to the relevant handbook chapter.

## [2.55.0] - 2026-08-13

- **`/lb` reads as a column.** The call list sits in a quoted block, each row
  led by a tier icon (10x, 5x, 2x, 1.2x, flat, below 1x), one call per line.
- `/lb` now shows 10 calls instead of 6. Display names with line breaks can no
  longer split a row.

## [2.54.0] - 2026-08-12

_Internal changes only; no public notes for this release._

## [2.53.0] - 2026-08-11

- **Holder Scan button on the group auto-scan card.** It posts the holder and
  wallet-cluster report directly under the card, leaving the card in place.
- The card's other button is renamed `TA Analysis`; it works as before.

## [2.52.0] - 2026-08-09

_Internal changes only; no public notes for this release._

## [2.51.1] - 2026-08-10

- **Dormant tokens that wake up get a card again.** Old tokens with very thin
  chart history are answered in groups and by `/don` instead of staying silent.
- Such cards now read "No chart history" rather than calling a months-old
  token a fresh launch.

## [2.51.0] - 2026-08-09

- **Auto-scan can skip fresh launches.** A new "Fresh launches" switch under
  auto-scan (off by default) limits unprompted cards to tokens with enough chart
  history for a full analysis. `/don` still answers everything.
- `/autoscan` takes `on|all|ta|off`.

## [2.50.2] - 2026-08-09

- **`/help` now lists only commands you can use.** Owner-only commands are no
  longer shown to group members or other users.

## [2.50.1] - 2026-08-09

- **Calls posted by a linked channel are credited to that channel** on `/lb`
  and `/pnl`, instead of all landing on one "@Telegram" caller.
- "@" is no longer added in front of display names that are not usernames.

## [2.50.0] - 2026-08-09

- **New: `/lb`, a per-group leaderboard** of who called what and how it did,
  scored on the peak multiple since the call, with 1D / 1W / 2W / 1M / all-time
  filters.
- Groups can switch it off in `/setup`. `/pnl` and `/lb` share the same peak
  figures.

## [2.49.0] - 2026-08-09

- **Holder analysis on BNB Chain is more resilient.** When the primary holder
  data is unavailable, the distribution, wallet quality and security block
  still load, without wallet clusters.

## [2.48.0] - 2026-08-08

_Internal changes only; no public notes for this release._

## [2.47.0] - 2026-08-08

_Internal changes only; no public notes for this release._

## [2.46.1] - 2026-08-08

_Internal changes only; no public notes for this release._

## [2.46.0] - 2026-08-08

- **The first holder scan of a token is faster**, with no change to the wallets,
  funders or clusters it reports.

## [2.45.0] - 2026-08-08

- **The Holder Analysis button is faster**, and several people tapping it on
  the same token in a group now share one result instead of each waiting for
  their own.

## [2.44.1] - 2026-08-08

- **Fixed cards that mixed two tokens.** On some pools the chart and zones
  described the other asset in the pair, producing absurd entry zones and
  upside figures. Candles now always match the scanned token.
- A chart series that cannot match the token's price is rejected rather than
  analysed.

## [2.44.0] - 2026-08-04

_Internal changes only; no public notes for this release._

## [2.43.0] - 2026-07-31

- **Holder Analysis now includes a wallet cluster map image**: bubbles sized by
  share of supply, clusters outlined, funder arrows, in black and white.
- It uses the same layout as the Web Analyzer's map for the same token.

## [2.42.2] - 2026-07-31

- The Web Analyzer's holder analysis now shows a proper error on a server
  failure instead of reporting that the service could not be reached.

## [2.42.1] - 2026-07-31

- Scan output no longer names third-party data providers: the holder security
  block is headed "Security" and the footer link reads "View Chart".

## [2.42.0] - 2026-07-29

_Internal changes only; no public notes for this release._

## [2.41.1] - 2026-07-29

_Internal changes only; no public notes for this release._

## [2.41.0] - 2026-07-29

_Internal changes only; no public notes for this release._

## [2.40.1] - 2026-07-28

- The `/pnl` card caption is one line again, without the promo line.

## [2.40.0] - 2026-07-27

- **The `/don` chart labels its window high honestly** (e.g. "3W HIGH") and
  says ATH only when it can prove it; a lifetime rail shows the full ATL to ATH
  range beside the chart.
- The chart now matches the Web Analyzer's design, with legible candles and
  non-overlapping price labels, and renders several times faster.

## [2.39.0] - 2026-07-27

- **Token age is now shown to the minute**: `33m old`, `1h 35m old`,
  `4d 7h old`. Ages round down, so a 33-minute-old pair no longer reads
  `1h old` and a very fresh one no longer reads `0h old`.
- The bot and the Web Analyzer use the same age label.

## [2.38.0] - 2026-07-27

- **The bot introduces itself when added to a group** with a setup card:
  what it does, whether it has the admin rights it needs, and a button to
  re-check them.
- Admins can switch **auto-scan** (on by default) and **PNL cards** per group
  with a tap. `/setup` reopens the menu; `/autoscan on|off` still works.

## [2.37.1] - 2026-07-27

- Charts for fresh launches now appear from about five minutes after the
  pool opens, instead of only after ten minutes.

## [2.37.0] - 2026-07-27

- **The fresh-launch card now includes a 1-minute price chart.** It shows
  candles and the current price only: no score, no entry/exit zones and no
  support/resistance lines, since a few minutes of data cannot support them.
- Chart headers and axis labels now match the actual timeframe and span.

## [2.36.0] - 2026-07-27

- **Freshly launched tokens now get a card** in `/don` and group auto-scan
  instead of "No OHLCV data". It shows an on-chain read (liquidity ratio,
  unlock overhang, buy/sell pressure) and no TA score.
- The liquidity verdict now falls back to FDV when no market cap is
  reported, so thin launches still get a liquidity warning.

## [2.35.0] - 2026-07-26

- **Short-term entry/exit zones can no longer invert.** When the 72h range
  is too narrow to trade, the card now says so, e.g. `No tradable range —
  72h band is only 0.2% wide.`, instead of printing crossed zones.

## [2.34.2] - 2026-07-26

- The group short card uses new emojis for the market line and the
  short-term and long-term sections, so the two horizons are easier to tell
  apart.

## [2.34.1] - 2026-07-26

- **The group short card now shows price, market cap and liquidity**, e.g.
  `$0.000400 · MCap $4.2M · Liq $310K`. Missing values are left out, and
  market cap falls back to FDV.

## [2.34.0] - 2026-07-26

- **Group auto-scan:** paste a contract address in a group and the bot
  answers with a short card (score, entry/exit zones for both horizons,
  estimated upside) and a `📊 Full Analysis` button, with no `/don` needed.
- `📊 Full Analysis` replaces the short card with the full card and chart.
  Private chats and `/don <token>` still return the full analysis.
- `/autoscan on|off` lets group admins turn it off. The bot needs admin
  rights in the group to see pasted addresses.

## [2.33.0] - 2026-07-26

- Groups now have an hourly scan limit in addition to the per-minute one.
  Short bursts still work. When a group hits the limit, the reply suggests
  scanning in a direct message, and long waits are shown in minutes.

## [2.32.1] - 2026-07-26

_Internal changes only; no public notes for this release._

## [2.32.0] - 2026-07-26

- **`/don` now has per-user and per-group rate limits**: by default 3 scans
  a minute and 20 an hour per user, and 8 a minute per group. Private chats
  count only against the per-user limits.
- Many people scanning the same token at the same time now get their results
  faster.

## [2.31.0] - 2026-07-26

_Internal changes only; no public notes for this release._

## [2.30.0] - 2026-07-25

- **Holder analysis on Solana is faster** and handles more users at once.
- Sniper and bundler figures now show what those wallets hold **now**.

## [2.29.0] - 2026-07-25

_Internal changes only; no public notes for this release._

## [2.28.0] - 2026-07-24

_Internal changes only; no public notes for this release._

## [2.27.0] - 2026-07-24

_Internal changes only; no public notes for this release._

## [2.26.0] - 2026-07-24

- **In a private chat with the bot, just paste a contract address or
  ticker** to scan it, no `/don` needed. In groups, `/don` is still
  required.

## [2.25.0] - 2026-07-24

_Internal changes only; no public notes for this release._

## [2.24.0] - 2026-07-23

_Internal changes only; no public notes for this release._

## [2.23.0] - 2026-07-23

_Internal changes only; no public notes for this release._

## [2.22.0] - 2026-07-23

_Internal changes only; no public notes for this release._

## [2.21.0] - 2026-07-23

- A slow scan no longer holds up other users' commands, and many people
  scanning the same trending token at once get their results faster.
- `/don` now limits how many scans one user can run per minute.

## [2.20.2] - 2026-07-23

- The `/pnl` caption now ends with a tappable mention of the bot, so people
  who see a shared card can open it and try `/don` right away.

## [2.20.1] - 2026-07-23

- **`/pnl` no longer replies in groups when there is nothing to show**
  (no argument, or a token the group never scanned).
- The PNL card drops the duplicate percent badge beside the multiplier.

## [2.20.0] - 2026-07-23

- **New `/pnl` command (groups only).** The bot remembers the first `/don`
  scan of each token in a group. `/pnl <token>` then posts a shareable card
  with the multiplier since that scan, First Scan / ATH / Profit, and who
  scanned it first.

## [2.19.0] - 2026-07-21

_Internal changes only; no public notes for this release._

## [2.18.7] - 2026-07-21

_Internal changes only; no public notes for this release._

## [2.18.6] - 2026-07-16

- The Web Analyzer's social and holder panels work again after a service
  failure in the previous release.

## [2.18.5] - 2026-07-16

_Internal changes only; no public notes for this release._

## [2.18.4] - 2026-07-16

_Internal changes only; no public notes for this release._

## [2.18.3] - 2026-07-13

- **Holder analysis on EVM chains now shows the real total holder count**
  (e.g. 23,958 instead of `97+`). The `+` suffix appears only when the
  total is not known.

## [2.18.2] - 2026-07-12

_Internal changes only; no public notes for this release._

## [2.18.1] - 2026-07-12

- Fewer `/don` scans fail with "No OHLCV data" when market data is busy.
  The bot now waits and retries more carefully.

## [2.18.0] - 2026-07-12

- **Holder analysis on Ethereum, Base and Robinhood Chain** no longer
  fails with "Could not fetch holder data" when the main holder data is
  unavailable. Wallet clusters still form.

## [2.17.0] - 2026-07-12

- **Robinhood Chain is now supported** in `/don`: search, charts and TA,
  plus holder and cluster analysis.

## [2.16.0] - 2026-07-11

- **BSC tokens can now be found and scanned with `/don`.**
- Charts and analysis now work for more tokens whose price history was
  missing from the main market data.

## [2.15.0] - 2026-07-11

- **The Web Analyzer's holder analysis now covers Ethereum, Base, BSC and
  Robinhood Chain**, with the same holder distribution, wallet clusters and
  security block as the Telegram bot.

## [2.14.0] - 2026-07-11

- **Holder Analysis now includes a security block**: honeypot status,
  buy/sell tax, a rug-risk score, mint/freeze renounced, and sniper, insider,
  bundle and smart-money figures.
- A token reported as a honeypot gets a warning at the top: `⛔ HONEYPOT —
  sells are blocked. Do not buy.`
- The Social Sentiment button now shows for more EVM tokens.

## [2.13.0] - 2026-07-11

- **The `👥 Holder Analysis` button now works for Ethereum, Base and BSC
  tokens**, not just Solana: holder distribution, wallet clusters and
  sniper, bundler and insider signals.

## [2.12.0] - 2026-07-11

_Internal changes only; no public notes for this release._

## [2.11.0] - 2026-07-11

- **Price charts** no longer report "no data" when market data is briefly
  unavailable; short-lived failures are now retried before giving up.

## [2.10.0] - 2026-07-11

- **Holder analysis** marks each wallet cluster as strong or weak evidence,
  and the summary shows how much of the supply sits in strong clusters.
- **Bubble risk** is now graded on strong-evidence clusters only; weak links
  can raise Low to Mid but never to High on their own.
- Snipers and Bundle signals are no longer dropped on popular, long-lived
  pools, and exchange wallets are recognised more reliably.

## [2.9.0] - 2026-07-11

- **Launch signals** are more precise: on tokens with a long trading history,
  later buyers are no longer mislabelled as snipers or bundles.
- Sells into the pool are no longer counted as launch buys, and the dev
  wallet is only named when it can be identified with certainty.
- Clusters built only on weak links need more wallets before they are shown.

## [2.8.0] - 2026-07-10

- **Web Analyzer bubble map** now tags wallets by role (sniper, bundle,
  insider, fresh, dev) and shows which wallet funded each cluster.
- The share of supply held in the liquidity pool is reported as well.

## [2.7.0] - 2026-07-10

- **The Web Analyzer** now shows holder analysis: holder distribution,
  wallet clusters, bubble risk and launch signals, with an interactive
  cluster map. Same analysis as the Telegram Holder Analysis button.

## [2.6.1] - 2026-07-06

- **Snipers and Bundle** supply shares were reported far too low on many
  tokens; the amount bought at launch is now measured correctly.

## [2.6.0] - 2026-07-06

- **Snipers and Bundle** now show the share of supply bought at launch and
  what is still held today (e.g. "sniped 32% → 0% now").

## [2.5.0] - 2026-07-06

_Internal changes only; no public notes for this release._

## [2.4.4] - 2026-07-06

- The holder line now reads `Largest wallet` instead of `Largest owner`.

## [2.4.3] - 2026-07-06

_Internal changes only; no public notes for this release._

## [2.4.2] - 2026-07-06

- **Fixed:** wallet clusters no longer shrink when the same token is scanned
  repeatedly.

## [2.4.1] - 2026-07-06

- **Fixed:** the fresh-wallet signal no longer reads 0% on tokens that had
  been scanned before.

## [2.4.0] - 2026-07-06

- **Holder analysis** adds a Launch Signals line on Solana: fresh wallets,
  insiders, snipers and bundles among the largest holders.

## [2.3.0] - 2026-07-06

- **Holder analysis** now covers the full holder set, which fixes the holder
  count and finds bundles among mid-ranked wallets.
- Concentration figures exclude the liquidity pool by design.

## [2.2.0] - 2026-07-06

- **`/don` Holder Analysis** now works per owner rather than per token
  account and detects wallet clusters ("bubbles") with a Bubble risk grade
  (Solana).

## [2.1.0] - 2026-07-05

- The Web Analyzer can now show X (Twitter) account intelligence for a
  token, served by the bot.

## [1.24.1] - 2026-07-03

_Internal changes only; no public notes for this release._

## [1.24.0] - 2026-07-03

_Internal changes only; no public notes for this release._

## [1.23.0] - 2026-07-02

- **`/don` THESIS** is now a data-driven checklist grouped by category.

## [1.22.0] - 2026-07-01

- **Long-term take-profit** in `/don` is now derived from resistance levels
  on the 4h chart.

## [1.21.4] - 2026-07-01

- **Fixed:** long-term upside could read lower than short-term upside when a
  token traded near its all-time high.

## [1.21.0 – 1.21.3] - 2026-07-01

- **X Intelligence** message redesigned with cleaner formatting and a
  mobile-friendly breakdown.

## [1.20.0] - 2026-06-30

- **X Intelligence** scores account age on a tiered scale calibrated for
  crypto projects.

## [1.19.0 – 1.19.6] - 2026-06-30

- **X Intelligence** lookups run server-side and are more reliable; several
  fixes.

## [1.18.0] - 2026-06-29

- **X Intelligence** reads the 25 most recent posts and tells original posts
  apart from retweets and replies.

## [1.15.0 – 1.17.0] - 2026-06-29

_Internal changes only; no public notes for this release._

## [1.14.0 – 1.14.1] - 2026-06-25/28

- `/don` reads more price history, and the long-term entry zone now always
  sits at or below the short-term entry zone.

## [1.13.0] - 2026-06-25

- **`/don`** recognises five new chart patterns and looks back over 60
  candles instead of 30.

## [1.12.0] - 2026-06-24

_Internal changes only; no public notes for this release._

## [1.10.0 – 1.11.1] - 2026-06-23/24

_Internal changes only; no public notes for this release._

## [1.9.0 – 1.9.1] - 2026-06-21

_Internal changes only; no public notes for this release._

## [1.8.0] - 2026-06-21

_Internal changes only; no public notes for this release._

## [1.7.0] - 2026-06-20

_Internal changes only; no public notes for this release._

## [1.5.0 – 1.6.1] - 2026-06-17/20

_Internal changes only; no public notes for this release._

## [1.4.0] - 2026-06-15

_Internal changes only; no public notes for this release._

## [1.3.0] - 2026-06-14

- **Fixed:** the bot stays responsive while longer requests are running.

## [1.2.0] - 2026-06-08

_Internal changes only; no public notes for this release._

## [1.1.0] - 2026-06

- **X Intelligence** added: a read on a token's X (Twitter) account.

## [1.0.0] - 2026-05

- First release of the DigitalDon Telegram bot with `/don` token analysis.
