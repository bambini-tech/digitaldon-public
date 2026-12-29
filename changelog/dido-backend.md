# Changelog — DiDo backend

Tags: `dido-backend/vX.Y.Z`. Versioned independently of the other components; see `versions.json` for the current set.
Each release lists what changed for users and integrators.

## [0.53.0] - 2026-12-29

- Share cards from DiDo and the Web Analyzer can be posted with a short link
  that shows the card.

## [0.52.1] - 2026-12-29

- Internal upkeep for DiDo's new share cards.

## [0.52.0] - 2026-12-26

- Internal changes only.

## [0.51.1] - 2026-12-26

- Internal changes only.

## [0.51.0] - 2026-12-23

- Internal changes only.

## [0.50.0] - 2026-12-23

- Internal changes only.

## [0.49.0] - 2026-12-23

- Internal changes only.

## [0.48.3] - 2026-12-13

- Solana buys paid in SOL keep their second route when the main router is busy.

## [0.48.2] - 2026-12-13

- Solana quotes no longer fail when the network node answering is a moment behind.

## [0.48.1] - 2026-12-13

- Solana buys and sales have a second route: when the main router cannot be reached, another one quotes the trade, under the same checks.

## [0.48.0] - 2026-12-13

- Solana buys and sales no longer depend on a single routing service: when one is busy, another quotes the trade, with every safety check unchanged.
- When a trade cannot be quoted because a service is busy or unreachable, the message now says which step did not answer.

## [0.47.0] - 2026-12-13

- Sell a token on an EVM network and get paid in USDC on Solana, or sell a Solana token and get paid in an EVM network's dollar stable, in one step. The wallet that is paid signs in first, so a payout only ever goes to your own wallet.

## [0.46.0] - 2026-12-13

- Cross-chain buys paid with a Solana token now go through on long swap routes that were refused before as "no way to trade this" (for example BioLLM buying AUTONOMO on Robinhood Chain).
- A cross-chain buy is no longer refused when a routing service or a chain does not answer for a moment: DiDo asks once more before saying so.

## [0.45.1] - 2026-12-11

- Signing in to DiDo can no longer be blocked by someone requesting sign-in
  codes for your wallet's address.
- Browsers always reach DiDo's server over HTTPS, and its public status answer
  shows only that it is up and its version.

## [0.45.0] - 2026-12-11

- DiDo's own statistics now cover which features are used and which tokens
  are opened, tied only to the same anonymous browser id as the visitor count:
  no wallet, no amounts, nothing sent under Global Privacy Control or Do Not
  Track.

## [0.44.0] - 2026-12-11

- DiDo now counts its visitors, anonymously: a random id kept in your browser (no cookie), with no IP address or wallet stored, and nothing counted when your browser sends Global Privacy Control or Do Not Track.

## [0.43.1] - 2026-12-10

- Trade monitoring is more precise: trades that were never really sent no
  longer count as failures of a trading route.

## [0.43.0] - 2026-12-09

- DiDo Mobile's wallet reads can show realized as well as unrealized profit
  and loss, and a wallet's own trades in a token.

## [0.42.1] - 2026-12-09

- A Phantom sale that cannot go through now says why: a price move or a slow
  signature reads as "nothing moved, try again", not as the wallet's safety
  check.

## [0.42.0] - 2026-12-09

- Selling or buying on Solana with Phantom works again when Phantom adds
  its own safety checks to the transaction. DiDo still checks that the trade
  itself is unchanged before sending it.

## [0.41.0] - 2026-12-07

- A device that joined a holder pass with a code can use the pass but no
  longer change it; it can leave it, and signs in fully with a wallet on it.
- A pass that drops under the holding line in its first day is paused at
  once.

## [0.40.0] - 2026-12-07

- DiDo can now serve many more trade quotes at the same time.

## [0.39.0] - 2026-12-06

- DiDo on Android reads its prices, candles, trades and top holders through
  DiDo's own server, on a market-data plan of its own, so the app stays fast
  when many people open the same token. Nothing changes on the web.

## [0.38.0] - 2026-12-05

- Groundwork for DiDo on Android: signing in from the app. Nothing changes
  on the web.

## [0.37.0] - 2026-12-04

- Trades in DiDo no longer have a maximum amount, on one network or across
  networks, and there is no daily cross-chain limit.

## [0.36.0] - 2026-12-04

- A holder pass the team withdraws now stays withdrawn, and stops opening
  DiDo straight away.
- Signing someone else's phone link no longer pauses your own pass: their
  screen shows up on your pass card, where you can remove it.
- A stake moved on to another wallet no longer keeps the pass it backed
  open for two days.
- Trading across networks needs the wallet that pays to be signed in, so
  only its owner can start a cross-chain trade or use its daily limit.

## [0.35.0] - 2026-12-03

- DiDo moved to a partner's current interface ahead of the old one's
  retirement. Nothing changes in what you see or how a trade is checked.

## [0.34.0] - 2026-11-28

- DiDo's holder beta is now open from 5,000,000 $DON, added up over up to
  three wallets.

## [0.33.4] - 2026-11-26

- Fixed: some token purchases stopped with an internal error before the wallet was asked; they go through now.

## [0.33.3] - 2026-11-26

- Team wallets can now open DiDo's holder beta like any holder's wallet.

## [0.33.2] - 2026-11-26

- The token list behind "Pay with" loads reliably when several people open it at the same moment.

## [0.33.1] - 2026-11-24

- No visible change: the last piece for trading on Arbitrum in DiDo.

## [0.33.0] - 2026-11-24

- Trading on Arbitrum is ready to be switched on in DiDo.

## [0.32.2] - 2026-11-23

- A cross-chain buy is no longer refused as "cannot be sold" because of a
  momentary hiccup: the token's way out is checked a second time first.

## [0.32.1] - 2026-11-23

- Automatic slippage now fits cross-chain buys paid with a token, such as
  FARTCOIN into $DON, without setting your own.

## [0.32.0] - 2026-11-23

- Buy a token on Robinhood Chain, Base, Ethereum or Arc with any token in
  your Solana wallet (for example FARTCOIN into $DON), delivered to your
  EVM wallet, in one transaction.

## [0.31.0] - 2026-11-23

- Internal changes only.

## [0.30.0] - 2026-11-22

- Buy a token on Robinhood Chain, Base, Ethereum or Arc with SOL or USDC
  from your Solana wallet, delivered to your EVM wallet, in one
  transaction.

## [0.29.0] - 2026-11-22

- Internal changes only.

## [0.28.0] - 2026-11-22

- Buy a Solana token with ETH or USDC from Robinhood Chain, Base, Ethereum or
  Arc, delivered to your Solana wallet, in one transaction.

## [0.27.1] - 2026-11-20

- Internal changes only.

## [0.27.0] - 2026-11-19

- DiDo's holder beta: hold 10,000,000 $DON in up to three wallets, prove it
  with one free signature, and trade from any wallet. Holdings are checked
  again every few hours, with two days of grace if they dip below the line.

## [0.26.0] - 2026-11-18

- Your DiDo trade history is now available to your wallet: every buy and
  sell with what paid for it, where, its value, fee and transaction.

## [0.25.1] - 2026-11-17

- More headroom for trading when many people trade at once.

## [0.25.0] - 2026-11-17

- Where trading is offered is kept up to date automatically.

## [0.24.0] - 2026-11-17

- Trading is not offered in sanctioned and excluded regions. DiDo's analysis
  stays open everywhere; the trade sheet says so before a wallet is
  connected.

## [0.23.1] - 2026-11-16

- Buying a token on another network with USDC on Arc works.

## [0.23.0] - 2026-11-16

- When many people trade at once, a routing service at its limit is skipped
  for a moment and the other one quotes, instead of the quote failing.
- Buying with USDC on Arc works again, on Arc and into other networks.

## [0.22.0] - 2026-11-16

- A trade no longer stops with "Trading is paused" when one routing service
  is busy: the other one is checked and used.
- Fewer calls to the routing services per quote, so quotes stay available
  when many people trade at once.

## [0.21.0] - 2026-11-16

- The trade sheet's details now show which routing services were compared
  for your trade, and why the other one was not used.

## [0.20.1] - 2026-11-16

- The second routing service is cleared for use on six networks; it starts
  comparing prices on your trades once switched on.

## [0.20.0] - 2026-11-16

- Every trade on the same network now compares two routing services and
  takes the one that gives you more, about 0.15 % more on most trades
  recorded. If one service is down, the other still trades.

## [0.19.0] - 2026-11-15

- Tokens you bought in DiDo now show their profit and loss on the home's
  wallet card, once you sign in with your wallet.
- The gas top-up on a cross-chain buy now says when it is a standard amount
  because today's gas price could not be read.

## [0.18.0] - 2026-11-15

- Buying on Arc from another network can now include a little USDC for
  network fees, so you can sell later without topping up first.
- When no trade route can be found, the trade sheet now says why.

## [0.17.0] - 2026-11-15

- Sell a token and be paid out in USDC on another network, in one
  transaction. If the payout fails, the proceeds come back on the token's
  network.

## [0.16.0] - 2026-11-15

- A cross-chain buy can now be paid with a token you hold on another
  network, swapped and sent in one transaction.

## [0.15.0] - 2026-11-15

- A cross-chain buy can now be paid with the stablecoin you hold on another
  network, not only its own coin.
- Gas for later: a cross-chain buy into a network where you hold too little
  of its coin to sell can bring some along, sized from that network's
  current gas price.

## [0.14.1] - 2026-11-14

- Listing your tokens never slows down wallet scans.

## [0.14.0] - 2026-11-13

- DiDo can list the tokens you hold on a network, so you pick the one to pay
  with or be paid in rather than pasting its address.

## [0.13.1] - 2026-11-13

- Arc is switched on for trading in DiDo.

## [0.13.0] - 2026-11-13

- Arc joins the networks DiDo trades on: buy Arc tokens with USDC on Arc, or
  with the ETH you hold on Robinhood Chain.

## [0.12.0] - 2026-11-13

- Buy a token on Base or Ethereum with the ETH you hold on Robinhood Chain,
  in one signature. If the purchase cannot complete, your
  deposit is refunded on the network that paid.
- The token is checked for a way back out on its own network before you
  sign, as for any buy.

## [0.11.0] - 2026-11-13

- Trade one token for another in a single transaction: pay for a token with
  another token you hold, or take a sale's proceeds in a token, from $5.
- The same 1 % fee, charged once, and the token you receive is checked for a
  way back out before you sign.

## [0.10.0] - 2026-11-13

- Quotes now state the route's own fee alongside DiDo's, so the full cost of
  a trade can be shown before it is confirmed.

## [0.9.0] - 2026-11-12

- Trades can use automatic slippage (tighter on networks with a public
  mempool) or your own setting from 0.1 % to 20 %.
- A buy's quote now says how much selling right back would return, so a
  token that keeps a lot on every trade (a tax or a thin pool) is visible
  before you buy.

## [0.8.3] - 2026-11-12

- Trading in DiDo works again on Robinhood Chain, Ethereum and Base after
  a change at our swap provider.

## [0.8.2] - 2026-11-12

- No visible change yet: groundwork for trading through Relay's current
  contracts.

## [0.8.1] - 2026-11-10

- No visible change: groundwork for trading on Ethereum and Base in DiDo.

## [0.8.0] - 2026-11-10

- DiDo's trading service is ready for Ethereum and Base next to Robinhood
  Chain.

## [0.7.2] - 2026-11-10

- No visible change for DiDo's users.

## [0.7.1] - 2026-11-10

- Security updates to DiDo's trading service.

## [0.7.0] - 2026-11-10

- No visible change for DiDo's users.

## [0.6.2] - 2026-11-09

- Fewer "no way to trade this" answers on fresh Solana tokens.

## [0.6.1] - 2026-11-09

- No visible change: groundwork for DiDo's first test trades.

## [0.6.0] - 2026-10-29

- DiDo's trading service now names the two networks it trades at launch,
  Solana and Robinhood Chain.

## [0.5.0] - 2026-10-14

- DiDo's trading service now tells the terminal which networks it trades
  and how to add them to your wallet.

## [0.4.0] - 2026-10-14

- Safer trade records in DiDo's backend: a trade can no longer be blocked
  or misrecorded by someone else, and a trade that takes unusually long to
  land is flagged for a person to check. Trading is not open yet.

## [0.3.0] - 2026-10-13

- More groundwork for trading in DiDo: secure, encrypted storage for your
  DiDo trade history, and sign-in with your wallet so only you can see your
  own trade records. Nothing changes for users yet.

## [0.2.0] - 2026-10-08

- More groundwork for trading in DiDo: the supported chains and safe amount
  handling. Nothing changes for users yet.

## [0.1.0] - 2026-10-08

- Groundwork for DiDo's own backend. Nothing changes for users yet.
