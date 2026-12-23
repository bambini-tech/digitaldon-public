# Supported chains

## Always on

| Chain | Search | Chart & score | Holder analysis |
|---|---|---|---|
| **Solana** | ✅ | ✅ | ✅ full (owner-level) |
| **Ethereum** | ✅ | ✅ | ✅ full |
| **Base** | ✅ | ✅ | ✅ full |

## Also available

| Chain | Notes |
|---|---|
| **BSC** | On by default. Chart and score are full-strength; holder analysis has thinner evidence to work with than the three above. |
| **Robinhood Chain** | On by default. Newer chain — clustering, concentration, fresh wallets and insiders all work; sniper and bundle signals aren't available, and are omitted from the card rather than shown as zero. |
| **Arbitrum** | On by default. Chart and score are full-strength — Arbitrum has been indexed for years and the candle history is as good as Ethereum's. Holder analysis behaves like Robinhood Chain: clustering, concentration, wallet quality and insiders work, sniper and bundle signals aren't available and are omitted rather than shown as zero. |
| **Mantle** | On by default. Chart and score are full-strength — Mantle is indexed by both DexScreener and GeckoTerminal, so the candle history the score runs on is the same quality as Base's. Holder analysis behaves like Arbitrum: clustering, concentration, wallet quality and insiders work, sniper and bundle signals aren't available and are omitted rather than shown as zero. |
| **Arc** | On by default from day one — the chain's mainnet opened 2026-09-16 and this build was wired two days ahead of it. Chart and score are full-strength wherever a pair resolves: GeckoTerminal indexed Arc before launch, so the candle history the score runs on is the same quality as Base's. The caveat is discovery rather than analysis — a token has to be listed by DexScreener to be *found*, and DexScreener had not indexed Arc when this shipped, so an Arc search that comes back empty is far more likely to mean "not indexed yet" than "not covered". Holder analysis behaves like Arbitrum and Mantle: clustering, concentration, wallet quality and insiders work, while sniper and bundle signals aren't available and are omitted rather than shown as zero. Arc's gas token is USDC rather than ETH, which the wallet-value maths already accounts for. |
| **Quai Network** | On by default, as a partner network, and in DiDo first (the Web Analyzer and the widget follow). Quai's tokens trade on QuaiSwap and Quainance, which DexScreener does not index, so they are found through GeckoTerminal instead: paste a contract address, or name the chain (`chain=quai` in the API and MCP) when searching by ticker. Chart and score work on every Quai pool, but many pools are small and trade rarely, so a thin token can show a gappy chart or a "thin history" note before it has a score. Holder analysis reads Quai's own explorer: concentration, wallet quality, the launcher wallet and shared-funder clusters work; burn and system addresses are left out of the holder share, and snipers, bundles and security checks are not available yet and say so. Wallet scans cover Quai addresses (QUAI and tokens; Qi is not covered yet). |
| **Elysium** | On by default from its mainnet launch day (2026-11-09), in the Telegram bot, the API, the Web Analyzer, the widget and DiDo. Kinetiq's chain, with HYPE as its gas token. Chart and score work wherever a pair resolves: both DexScreener and GeckoTerminal index Elysium, though a days-old token naturally has a short history. Holder analysis reads Kinetiq's explorer: concentration, wallet quality, the launcher wallet and shared-funder clusters work, Uniswap v4 liquidity is counted as liquidity rather than a holder, and contracts are recognised from the chain itself. Security checks have no Elysium source yet and are absent. Wallet scans do not cover Elysium yet. |
| **Ink** | On by default since 2026-12-23, on every surface. Kraken's chain, with ETH as its gas token. Chart and score work wherever a pair resolves. Holder analysis behaves like Arbitrum: clustering, concentration, wallet quality and insiders work, sniper and bundle signals aren't available and are omitted rather than shown as zero. Wallet scans cover Ink too. |

Which chains are live is an instance-level setting. Out of the box all eleven are
on — Solana, Ethereum and Base always, plus BSC, Robinhood Chain, Arbitrum,
Mantle, Arc, Quai Network, Elysium and Ink — and an operator can narrow that list per
deployment.

## When a ticker exists on several chains

Searching `PEPE` will match tokens on more than one chain. Rather than picking
for you, the bot shows a disambiguation picker with the chain, price and
liquidity of each match, and you tap the one you meant. The Web Analyzer does the
same thing with a list of cards.

Contract addresses skip this entirely — a Solana mint or an `0x` address resolves
directly. (An `0x` address *can* exist on more than one EVM chain, so the chain
is taken from whichever pair actually resolves, and results are kept separate per
chain so Base and Ethereum never bleed into each other.)

## What "supported" actually needs

For a token to be analysable at all, three things have to line up:

1. **The pair is discoverable** — that's where price, liquidity, FDV, market cap
   and the 24h buy/sell split come from.
2. **Chart history exists for the pool** — no candles, no technical analysis.
   Very new or very thin pools often have none.
3. **There's enough of it** — below a small floor of usable candles there's
   nothing honest to compute.

If (2) or (3) fail on a token that's only a few days old, you don't get an
error — you get a
[fresh-launch card](../engine/onchain.md#fresh-launch-cards) built from chain
data instead. If the token is older than that, missing chart data means the
source failed, and the card says so rather than pretending the token is new.
