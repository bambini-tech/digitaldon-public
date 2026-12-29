# Changelog — DiDo terminal

Tags: `dido/vX.Y.Z`. Versioned independently of the other components; see `versions.json` for the current set.
Each release lists what changed for users and integrators.

## [0.125.0] - 2026-12-29

- Post on X: your post now carries a short dido.surf link that shows your card on its own.
- A clear step before X opens tells you the card is copied and how to attach the full image.

## [0.124.0] - 2026-12-29

- Share cards have layouts: put the chart on the left or the right, the data first, or everything in columns.
- Drag the sections on the card to arrange them your own way. Your layout is remembered.

## [0.123.1] - 2026-12-29

- Share cards show liquidity as one clear dollar figure: the real side of the pool, such as its ETH.

## [0.123.0] - 2026-12-29

- Share any token as a card: a share button in the top bar opens a window where you pick the style, the content (score, chart, TA ranges, clusters, market, HEY builder data) and the format.
- Post the card straight to X, save it, or copy the image or the link.

## [0.122.0] - 2026-12-26

- The holder map now marks Solana wallets seen trading through Pump's Terminal (formerly Padre), with their own card, clearly marked "not a cluster".

## [0.121.0] - 2026-12-26

- The holder map now has a Fomo card under its clusters, clearly marked "not a cluster". Open it to see each wallet seen trading through Fomo and its share, and to light them up on the map.

## [0.120.0] - 2026-12-26

- The holder map marks wallets seen trading through Fomo, on Solana and EVM chains, and a chip shows only those.

## [0.119.2] - 2026-12-23

- MetaMask could refuse trades on a network that DiDo had just added to it.
  DiDo now asks MetaMask for the missing permission and carries on with your
  trade.

## [0.119.1] - 2026-12-23

- Selling on a network your wallet does not know yet: DiDo now offers to add
  it in more wallets.
- When your wallet stops a trade, DiDo says why, in the wallet's own words.
- DiDo tells you before a buy when your wallet does not support that token's
  network, so you don't buy something you can't sell from it.

## [0.119.0] - 2026-12-23

- After a cross-chain buy you can sell right away with the gas that came with
  it, on every network. Before, DiDo could ask for more gas than it had sent.
- Cross-chain buys now bring $1 of gas for later sales, or a fifth of the buy
  when it is under $5.

## [0.118.0] - 2026-12-23

- DiDo is ready for trading on Ink: buys and sells there, and swaps in from
  other chains. It opens as soon as Ink is switched on.

## [0.117.0] - 2026-12-23

- Tokens on Ink open in DiDo: score, chart, trade levels, holder map and
  wallet view.

## [0.116.1] - 2026-12-19

- Your portfolio on DiDo's home is always ordered from the biggest holding
  to the smallest.

## [0.116.0] - 2026-12-18

- The HEY builder card now sits at the bottom left of the map, just above the zoom buttons, clear of the map's notices at the top. Opened, it grows upward; you can still drag it anywhere.

## [0.115.1] - 2026-12-18

- DiDo now identifies itself to HEY Research Lab when it reads a builder card, so HEY can count DiDo's use and list DiDo among the projects built with HEY.

## [0.115.0] - 2026-12-18

- The HEY builder card no longer sits under the map's loading notice or behind an open wallet: it moves below the notice and beside the wallet on its own, and back when they close. Once you drag it somewhere, it stays where you put it.

## [0.114.0] - 2026-12-18

- The HEY Research Lab builder card now also appears on Base, Ethereum, BNB Chain and Elysium tokens HEY tracks, besides Robinhood Chain.

## [0.113.0] - 2026-12-18

- Robinhood Chain tokens tracked by HEY Research Lab now show a builder card on the left of the field: whether the project is shipping, its recent commits, ships and last release, in HEY's own words, with a link to the full evidence on HEY.
- Open the card for the project's last eight weeks of building, its repository, latest release and recent ships, and whether it kept building through a price drawdown. Drag it anywhere like the chart; double-click its title to send it back.
- The card is building evidence, not a rating, and it only appears when HEY has measured the project's activity.

## [0.112.0] - 2026-12-17

- The highlighted picks on the discovery field now show their token's logo inside the bubble, so they stand out from the rest of the field.
- The field reads as a map: faint lines mark +25 %, +50 % and +100 % of room to the sell level, and each pick sits left or right by its last hour (falling to rising).
- Closing the "since you were here" pill over the field no longer clears the list: the full summary stays in the side panel until you mark it as seen there.

## [0.111.0] - 2026-12-16

- DiDo now picks its display for your device: **Auto** is the new default. It runs the full look, and switches to Lite on its own, once, when your computer cannot keep up, with a note and a one-click way back.
- The display switch on the home now offers auto · full · lite. On a phone, tap the gauge to choose.
- Switching between Full and Lite now fades softly, and you can switch back and forth as often as you like.

## [0.110.1] - 2026-12-16

- In Lite, a token's holder map now appears already in place, without the bubbles popping in and settling, so opening a token is lighter on slower computers too.

## [0.110.0] - 2026-12-16

- New: a performance switch on the right of DiDo's home bar: a small gauge with **Full** and **Lite**. **Lite** keeps every number, map and chart and the same layout, without the moving background, the glass blur and the animations, for older or lighter computers. **Full** is DiDo as before.
- Your pick is remembered on this device and applies at once, on every page.
- With your system's reduced-motion setting on, DiDo's background and home field now hold still too.

## [0.109.2] - 2026-12-14

- Pinch-zooming the home field is smooth: the field stays under your fingers and no longer jumps when you lift one.

## [0.109.1] - 2026-12-13

- Solana buys and sales have a second route when the main router cannot be reached.

## [0.109.0] - 2026-12-13

- Solana buys and sales keep working when one routing service is busy; DiDo checks every such trade itself before you sign.
- When a trade cannot be quoted because a service is busy or unreachable, the trade sheet now says which step did not answer.

## [0.108.0] - 2026-12-13

- Selling can now pay out across Solana and EVM networks: sell an EVM token for USDC in your Solana wallet, or a Solana token for dollars in your EVM wallet. The sheet names the wallet that is paid, and that wallet signs in first.

## [0.107.1] - 2026-12-13

- Cross-chain buys paid with a Solana token now go through on long swap routes that were refused before, and a quote is given a little longer when a service is slow to answer.

## [0.107.0] - 2026-12-11

- On laptop screens the DiDo home now shows the same three columns as a big
  screen: your watchlist, what changed and what you opened on the left, your
  wallet on the right, with the board in the middle.
- The side cards stay tidy on small and short screens: long lists scroll
  inside their card, and the wallet always shows its holdings and its links.

## [0.106.0] - 2026-12-11

- DiDo now counts which features are used and which tokens are opened, under
  the same anonymous browser id as its visitor count: no wallet, no amounts,
  nothing under Global Privacy Control or Do Not Track.

## [0.105.0] - 2026-12-11

- DiDo now counts its visitors, anonymously: a random id kept in your browser (no cookie), with only a coarse device type, where you came from, your time zone and your language. No IP address or wallet is stored, and nothing is counted when your browser sends Global Privacy Control or Do Not Track.

## [0.104.0] - 2026-12-11

- On a phone, a scanned token now opens on its holder map, with the chart as a sheet at the bottom: tap or pull it up for half or the whole screen, tap the map to lower it.

## [0.103.4] - 2026-12-10

- A wallet's realised profit or loss now shows in green or red, like the rest of its PnL.

## [0.103.3] - 2026-12-09

- The trading terms and the trade window no longer mention a beta.
- An old DiDo pass or invite link now opens DiDo itself.

## [0.103.2] - 2026-12-09

- Pinch-zooming the holder map on a phone is smooth and precise.

## [0.103.1] - 2026-12-09

- Trading on Solana with Phantom works again when Phantom adds its own
  safety checks to a trade.

## [0.103.0] - 2026-12-08

- DiDo can now be found through search engines once it opens to everyone.
- A shared dido.surf link's preview no longer mentions the holder beta.

## [0.102.4] - 2026-12-08

- Internal changes only.

## [0.102.3] - 2026-12-08

- A wallet opened from the holder map always lists its holding of the token
  you came from, even in wallets that hold thousands of tokens.
- Refreshing a combined EVM + Solana wallet keeps both halves.

## [0.102.2] - 2026-12-07

- Cross-chain buys typed in a coin now use the coin you pay with everywhere:
  choosing ETH to buy a Solana token shows, suggests and buys in ETH.
- Switching what pays keeps the same dollar value instead of reusing the
  figure in another coin.
- A cross-chain price that drifts for a moment is checked again on its own
  before the sheet says no.

## [0.102.1] - 2026-12-07

- A beta test link opened from another website now asks before it changes
  anything in your browser.
- Signing in a phone by code checks the phone's name before your wallet is
  asked to sign.

## [0.102.0] - 2026-12-05

- The picks on DiDo's home light up the moment the field appears, instead of
  sitting dimmed for a minute.
- Hovering the field is steady: no more flicker or magnifier cursor. Click
  the ground to close a card, double-click or double-tap to look closer.
- On phones: tap a bubble for its card (tap again to open it), double-tap
  to zoom, pinch to zoom, and the card no longer covers the bubble.

## [0.101.4] - 2026-12-04

- The WalletConnect window looks right again.

## [0.101.3] - 2026-12-04

- Before your wallet is asked to sign your holder proof, DiDo checks that
  the text is exactly its own, and refuses anything else.
- A holder pass the team withdraws stops opening DiDo straight away.
- Trading across networks asks the wallet that pays to sign in once, so
  only you can start a cross-chain trade from it.
- Pages opened from a token link load correctly on every path.

## [0.101.2] - 2026-12-01

- The discovery board's "next read" note shows how often the board refreshes
  (now every 90 minutes).

## [0.101.1] - 2026-12-01

- Shared dido.surf links show their preview card on X again.

## [0.101.0] - 2026-12-01

- Sharing a dido.surf link now shows a preview card: DiDo's home, what it
  is, and a button to open it.
- The page title reads "DiDo - DigitalDon DeFi Platform".

## [0.100.0] - 2026-11-28

- Liquidity in DiDo is the pool's real side: the ETH, SOL or stablecoin a
  seller is paid in, not the token's own side added to it. An estimated
  figure is marked "~".
- A token's chart and figures come from its pool with the most real
  liquidity, and liquidity reads like "$9.7K WETH · $21.9K pool": what
  sellers can be paid in, then the pool total as pool listings show it.
- The discovery board measures pools the same way and lets smaller pools in
  when their real side is solid; "established" and "small" follow it.
- The cards view now lists trending tokens too, running hot and what the
  bot's groups are calling, under the picks and clearly apart from them:
  ranked, with why each one is there, and no score or zone, since they are
  not picks. Only tokens with a logo are shown there.

## [0.99.2] - 2026-11-28

- The holder map names known holders (ENS names, known funds and services,
  multisigs) in its tooltips, cluster lists and wallet cards.

## [0.99.1] - 2026-11-28

- The holder beta's gate now shows the 5,000,000 $DON line.

## [0.99.0] - 2026-11-28

- The security strip has a new contract cell. Click it for a card with what
  the token's contract says about itself and who deployed it: source
  published or not, upgradeable or not, its owner functions, the deployer's
  wallet age and how many contracts it deployed before.

## [0.98.1] - 2026-11-28

- On a phone, WalletConnect's wallet list now fits the screen: it no longer
  runs off the right edge after you tap WalletConnect.
- The wallet chooser's "continue in WalletConnect…" line no longer overlaps
  the wallet's name on small screens.

## [0.98.0] - 2026-11-27

- The trades list under the chart keeps every trade it has seen while a token
  is open, up to 2,000, instead of only the latest 150. Older ones are a
  "show more" away, and the filters search all of them.
- The foot of the list says how many trades it holds and how far back they go.

## [0.97.2] - 2026-11-27

- A token with a fake pool (quoted in a thin coin with an inflated price, so it
  lists a huge but worthless liquidity) no longer shows that pool's price and
  market cap: the scan reads the pool its real trading agrees on.

## [0.97.1] - 2026-11-27

- WalletConnect's QR code window no longer logs a style error in the browser console.

## [0.97.0] - 2026-11-27

- You can now connect a wallet with WalletConnect: scan a QR code with your phone's wallet app, or open it from the phone itself. It sits beside the browser wallets DiDo finds on its own, in the wallet chooser and on the holder-beta page.
- WalletConnect covers EVM wallets for now; Solana wallets connect as before.

## [0.96.1] - 2026-11-26

- DiDo's browser tab now shows the DigitalDon icon and the name "DiDo - DeFi Platform".

## [0.96.0] - 2026-11-26

- The holders' beta opens with a glass pop-up in front of DiDo's home, blurred behind it.

## [0.95.0] - 2026-11-24

- DiDo on phones, revised: the chart, the trades strip, the Buy · Sell bar
  and the holder map now stack cleanly instead of covering each other, and
  every chart control is in thumb reach.
- Turn your phone sideways for a two-column view: the map on the left, the
  chart full height on the right.
- Press and hold on the chart to read a candle's open, high, low and close.
- Fixes on phones: the search keeps its field on the home page, a page that
  could not open has a way home, and tooltips no longer stick after a tap.

## [0.94.0] - 2026-11-24

- Tokens handed to your wallet that you never bought, the way most scam
  tokens arrive, no longer show up as your money: they are left out of your
  portfolio total and never offered to pay with or receive in a trade.
- Your full portfolio lists them on asking. If one is yours (a gift, an
  exchange withdrawal), mark it as trusted and it counts like any holding.
- A token DiDo could not check is marked "not checked" where you pick what
  to pay with.

## [0.93.1] - 2026-11-24

- Trading on Arbitrum, once it is switched on.

## [0.93.0] - 2026-11-24

- Before your first trade, DiDo shows a short beta notice in plain words
  (what the beta is, that every trade is yours to sign, the risks, where
  trading is not offered). Agree once and it is not asked again.

## [0.92.5] - 2026-11-23

- The trade sheet is calmer: the essentials at a glance, the route and the
  fine detail one tap away under Details.

## [0.92.4] - 2026-11-23

- Buying an EVM token with a Solana token or SOL no longer stops with
  "doesn't match the quote".

## [0.92.3] - 2026-11-23

- Wallet cards show the logos of Robinhood Chain tokens like $DON, and SOL's
  own logo.
- "Pay with" shows every coin's and token's logo.

## [0.92.2] - 2026-11-23

- Cross-chain buys paid with a token no longer need a custom slippage.

## [0.92.1] - 2026-11-23

- "Pay with" names tokens like FARTCOIN by their symbol, not their address.

## [0.92.0] - 2026-11-23

- "Pay with" on a token from Robinhood Chain, Base, Ethereum or Arc lists
  the tokens in your connected Solana wallet: pick one, sign once in your
  Solana wallet, and the token arrives in your EVM wallet.

## [0.91.0] - 2026-11-23

- Internal changes only.

## [0.90.0] - 2026-11-22

- With a Solana wallet connected beside your EVM wallet, "Pay with" on a
  token from Robinhood Chain, Base, Ethereum or Arc lists SOL and USDC: your
  Solana wallet signs once and the token arrives in your EVM wallet.

## [0.89.0] - 2026-11-22

- Internal changes only.

## [0.88.0] - 2026-11-22

- Buy a Solana token with ETH or USDC from another network, received in your
  Solana wallet: pick the network under "Pay with".

## [0.87.0] - 2026-11-22

- The wallet card shows the holdings at once; PnL fills in after.
- Solana tokens bought in DiDo show their PnL on the home's wallet card.

## [0.86.0] - 2026-11-22

- Add your Solana wallet beside MetaMask straight from the home's wallet card
  or the wallet menu, and pick any Solana wallet (Phantom, Solflare, …).

## [0.85.0] - 2026-11-22

- Your Solana wallet now has a portfolio in DiDo: holdings, value, NFTs,
  entries and PnL, on the home and under the wallet chip.
- With an EVM and a Solana wallet connected, DiDo shows one combined
  portfolio, and a filter shows either wallet on its own.
- Solana holders on the holder map open as a wallet, like EVM ones.

## [0.84.0] - 2026-11-22

- Connect an EVM wallet and a Solana wallet at the same time: DiDo uses the
  right one for the token on screen, with no reconnecting or switching.
- Phantom and other multichain wallets connect their Solana side from the
  wallet card in one click.
- Signing in to see your PnL with one wallet keeps the other signed in.

## [0.83.0] - 2026-11-20

- The home page runs much smoother: the field of picks and the frosted
  background now take a fraction of the work to draw, on phones and on
  large screens, with the same look.
- The ring of light around a pick is drawn as one smooth fade.

## [0.82.0] - 2026-11-20

- DiDo's beta can be opened to $DON holders: hold 10,000,000 $DON, prove it
  once with the wallet that holds it (one free signature, nothing is sent),
  and trade from any wallet you like.
- Up to three wallets add up, a phone can sign for your computer by QR code,
  and team invites open DiDo without a holding.
- DiDo remembers your browser: coming back opens straight in, and your pass
  number sits in the top bar with its card (wallets, devices, add a phone,
  leave).

## [0.81.0] - 2026-11-19

- Hovering a token on the home's field shows its logo in the corner of the
  card, and the card is now frosted glass, so the field shows through it.

## [0.80.0] - 2026-11-19

- The highlighted picks on the home's field are larger glass spheres, so
  they stand out from the rest of the field.
- A ring of light around each pick shows how much of its planned move is
  still ahead at today's price. It shrinks as the price climbs toward the
  sell level and grows back on a dip. Hovering a pick gives the number.
- Picks no longer slide under the "since you were here" note at the top of
  the field.

## [0.79.0] - 2026-11-19

- The watchlist stays in view on the home: "since you were here" now stops at
  a set height and scrolls, and "opened lately" takes the least room.
- Portfolio rows (the wallet card on the home and the portfolio under the
  wallet chip) show how many tokens you hold, beside each position's share.

## [0.78.0] - 2026-11-18

- Your wallet signature now keeps your trade history and PnL open on this
  device for 7 days, instead of asking again on every visit or reload.

## [0.77.0] - 2026-11-18

- The trade history now shows your trading volume: everything you bought and
  sold in DiDo, together.
- Profit and loss is coloured everywhere: green with ▲ for a gain, red with
  ▼ for a loss, in the trade bar, your position, the wallet view and your
  portfolio.
- The trade bar shows your position as a wallet icon, its value and its
  PnL, on one tidy line.

## [0.76.0] - 2026-11-18

- Clicking your connected wallet on any token now shows your whole
  portfolio right there: total value, open profit and loss, and every token
  you hold with its value and PnL. Click a token to open it.
- Your budget to trade with is one total across networks; the breakdown per
  network is one tap away.
- New "Trade history": every buy and sell you made in DiDo, with what paid
  for it, where, its value, fee and transaction link. Export it as CSV or
  JSON for your own bookkeeping. Only your wallet can open it.

## [0.75.0] - 2026-11-18

- "Since you were here" now tells you what changed since your last visit:
  your watched tokens reaching their buy zone or sell level, your wallet's
  change, new tokens on the board, the ones that left and why, what came and
  went while you were away, and how the last picks did.
- It shows over the field on every screen, as a chip on phones, and the
  board marks the tokens that are new since your visit. "got it" clears it.
- A watched token that sits on the board now reads the board's latest plan
  everywhere, not the one from when you last opened it.

## [0.74.0] - 2026-11-18

- Bubbles moved up toward the top bar now slide under it like behind frosted
  glass, instead of being cut off, while the bar stays readable.

## [0.73.2] - 2026-11-18

- A token now loads over the full-screen background instead of a dark panel.
- The loading animation shows the token's logo as soon as it is known.

## [0.73.1] - 2026-11-18

- The background now runs over the whole screen, top bar included, with no
  dark strip or line under it.
- With a token open, the search sits in the middle of the top bar, between
  the token's numbers and its safety checks.

## [0.73.0] - 2026-11-17

- A cleaner top bar: it fades into the map instead of sitting on a strip,
  with the token on top and its numbers and safety checks on a second line.
- Every number (price, 24h, market cap, liquidity, volume, age) and every
  safety check now shows in full on a normal screen, and the price is back
  on phones.

## [0.72.0] - 2026-11-17

- The home wallet card lists your network coins (ETH, USDC on Arc, ...) among
  your holdings.
- Tokens bought through DiDo show their entry and profit or loss on the home
  wallet card without signing in.

## [0.71.0] - 2026-11-17

- In regions where trading is not offered, the trade sheet says so right
  away; charts, holder maps and security checks stay open to everyone.

## [0.70.0] - 2026-11-16

- The full wallet says how many unsolicited airdrops it left out.

## [0.69.1] - 2026-11-16

- Buying a token on another network with USDC on Arc works.

## [0.69.0] - 2026-11-16

- An open trade sheet stops refreshing its price while you are away and
  picks up again the moment you are back.

## [0.68.0] - 2026-11-16

- The token band now shows how old the token's pool is (e.g. "age 3d"),
  with the exact creation date on hover.
- Opening a wallet from the map no longer leaves the wallet window mostly
  off screen when it was last moved near the bottom: it now grows upward
  and stays fully in view.

## [0.67.1] - 2026-11-16

- The trade sheet says when the trading services did not answer, instead of
  saying trading is paused.

## [0.67.0] - 2026-11-16

- The trade sheet's details show which routing services were compared for
  your trade, and why the other one was not used.

## [0.66.2] - 2026-11-16

- Tokens dropped into your wallet unasked, with only a tiny market behind
  them, no longer show in "Pay with" or count as money you can spend: a
  balance now shows only when its market could actually pay for it.

## [0.66.1] - 2026-11-16

- Ready for trades routed through the second routing service.

## [0.66.0] - 2026-11-16

- The home's field shows a countdown to the next market read, and says when
  a new read has just come in, so you can be there for the fresh picks.

## [0.65.1] - 2026-11-16

- Prepares the trade sheet for a second routing service: nothing changes
  until it is switched on.

## [0.65.0] - 2026-11-16

- Buy in one tap from the token page: $10, $50 or $100 beside Buy opens the
  trade ready to confirm. Your wallet still asks before anything is sent.

## [0.64.1] - 2026-11-16

- Token logos stay on screen while the home refreshes, instead of turning
  into initials for a moment.
- The watchlist now has the most room on the home's left side; recently
  opened tokens take less.

## [0.64.0] - 2026-11-15

- Tokens you bought in DiDo now show their profit and loss on the home's
  wallet card, once you sign in with your wallet. Signing in signs a
  message, never a transaction.
- Signing in now lasts until you close the tab, not just until a reload.
- The gas top-up on a cross-chain buy now says when it is a standard amount.

## [0.63.0] - 2026-11-15

- Buying on Arc from another network can now include a little USDC for
  network fees, so you can sell later without topping up first.
- When no trade route can be found, the trade sheet now says why.

## [0.62.0] - 2026-11-15

- Sell a token for USDC on another network in one step: pick where the
  money should arrive. DiDo never picks another network for you.

## [0.61.0] - 2026-11-15

- On a wide screen the DiDo start page now shows your watchlist and the
  tokens you opened lately on the left, and the wallet you connected last
  on the right: its worth, its holdings and their profit or loss.
- A token you buy through DiDo joins your watchlist by itself.
- "Since you were here" lists what changed on your tokens since your last
  visit; a first visit gets a short introduction instead.
- One button hides every amount on the wallet card.

## [0.60.1] - 2026-11-15

- The DiDo logo at the top left looks right again.

## [0.60.0] - 2026-11-15

- Pay for a cross-chain buy with a token you hold on another network. DiDo
  lists them in the picker; it never picks one for you.

## [0.59.0] - 2026-11-15

- Pay for a cross-chain buy with the stablecoin you hold on another network.
  When nothing on the token's network covers it, DiDo picks that first.
- Gas for later: buying on a network where you hold too little of its coin
  to sell, DiDo brings some along, sized from that network's current gas
  price. One tap turns it off.

## [0.58.0] - 2026-11-14

- One trade sheet for everyone: no more Easy and Pro. Paying from another
  network and paying with a token you hold are there for every trader.
- DiDo picks the coin that pays, from every network your wallet holds coins
  on, and says which and why; one tap shows everything you hold, by value,
  to choose another.
- The details (route, full cost, minimum, slippage) fold under the quote;
  a setting of your own always shows on the sheet.
- The button says the whole trade, and a cross-chain buy shows its steps
  while it lands.

## [0.57.0] - 2026-11-14

- A refresh button in the wallet view scans the wallet again, so a trade you
  just made shows at once.
- Each network's tab keeps tokens under a dollar in one line, shown on
  asking, and says how many copycat tokens were hidden.

## [0.56.0] - 2026-11-13

- Paying with a token, DiDo lists the tokens you hold with their value: pick
  one instead of pasting its address.
- Pay with a share of a token: 25 %, 50 % or all of it.

## [0.55.0] - 2026-11-13

- Trading on Arc: pay with USDC on Arc, or buy Arc tokens with ETH from
  Robinhood Chain. Your wallet card shows Arc's USDC once.

## [0.54.0] - 2026-11-13

- Your wallet's card has a "Full portfolio" button: everything you hold
  across networks, what it is worth and your profit or loss.
- Messages no longer hide behind the Buy · Sell buttons after you have
  moved between tokens and wallets.

## [0.53.0] - 2026-11-13

- Pro mode can pay for a token from another network: buy on Base or
  Ethereum with what you hold on Robinhood Chain, in one signature.
- The quote shows the route across networks, and a purchase that cannot
  complete is refunded on the network that paid.

## [0.52.0] - 2026-11-13

- Pro mode can pay for a token with another token you hold, or take a sale's
  proceeds in a token, in one transaction from $5. Paste the token's address
  under Pay with or Receive.
- The quote says how much of your token leaves the wallet and what it is
  worth before you confirm.

## [0.51.0] - 2026-11-13

- The trade sheet has an Easy and a Pro mode. Easy keeps it to the amount,
  the cost and one button; Pro shows every option and the full quote.
- In Pro you choose the coin you pay with or receive (ETH or the USD
  stablecoin), separately from whether you type the amount in $ or ETH.
- DiDo picks the coin you hold more of by default, and if a coin runs short
  it offers the other one in one tap instead of switching silently.
- Long trade sheets now scroll instead of running off the screen.

## [0.50.1] - 2026-11-13

- The Buy · Sell buttons sit above the trail at the foot of the page with a
  clean gap, instead of covering it.
- Selling shows the right payout: the coin you receive (USD stablecoin or
  ETH, following the $ / ETH switch) and its dollar value on the button.

## [0.50.0] - 2026-11-13

- The trade sheet shows the whole cost of a trade, not only DiDo's fee:
  DiDo's fee, the route's fee, what the pools take (including a token's own
  pool fee) and the network fee, before you confirm.

## [0.49.0] - 2026-11-12

- The security strip shows a pool's own trade fee beside the token's tax,
  so a token with a 0 % tax that still costs 1.5 % a trade says so.

## [0.48.2] - 2026-11-12

- Your wallet's menu now shows your budget to trade with: the stable coin and
  the network's own coin (ETH on Robinhood Chain, Base and Ethereum) at the
  market price, per network and in total.
- A cleaner wallet menu: tap the address to copy it, and switch wallet or
  disconnect from a simple list.

## [0.48.1] - 2026-11-12

- The wallet chooser shows each wallet's logo in its real colours, Phantom's
  official logo included.
- The list of networks above the wallets is easier to read.

## [0.48.0] - 2026-11-12

- Slippage on the trade sheet: one slim line, automatic by default, that
  opens to set your own from 0.1 % to 20 %, with a clear warning when it is
  low, high, or open to front-running on a network with a public mempool.
  Your own setting and any warning always show on the line.
- Type a buy in dollars or in the network's own coin (ETH on Robinhood
  Chain, Base and Ethereum) with a one-tap switch; the other unit shows
  beside it.
- The quote's details say how much selling right back would return, and
  the sheet warns about tokens that keep a lot on every trade.
- DiDo checks the quote's guaranteed minimum against the slippage you chose
  before your wallet is asked.

## [0.47.0] - 2026-11-12

- Connecting a wallet now opens a chooser that lists every wallet installed
  in your browser, with its logo, so you pick the one you want.
- Click your connected wallet to see its address (with a copy button), the
  cash you can trade with on each network, and switch wallet or disconnect.
- On a phone without a wallet, DiDo offers to open itself inside MetaMask,
  Coinbase Wallet or Trust Wallet.
- Safer connections: a lookalike wallet extension is flagged instead of
  being picked, and if you switch account in your wallet, DiDo asks you to
  connect again before anything is signed.

## [0.46.5] - 2026-11-12

- No visible change yet: groundwork for trading through Relay's current
  contracts.

## [0.46.4] - 2026-11-11

- On the home field, the bubble under your pointer stops drifting, so
  clicking it always opens its menu instead of sometimes zooming into the
  empty field beside it.

## [0.46.3] - 2026-11-10

- Moving the chart no longer leaves a holder bubble wedged half under it.

## [0.46.2] - 2026-11-10

- No visible change: groundwork for trading on Ethereum and Base.

## [0.46.1] - 2026-11-10

- The field's zoom keeps its pace on slower computers instead of dragging.

## [0.46.0] - 2026-11-09

- New chain: Elysium. Elysium tokens open in DiDo with their chart, zones
  and holder map, and their trades link to the Elysium explorer.

## [0.45.3] - 2026-11-09

- Moving the linked chart and trades list together no longer stretches the
  list while it is being dragged.

## [0.45.2] - 2026-11-09

- The buy button no longer ignores a click right after you change the
  amount.

## [0.45.1] - 2026-11-09

- No visible change: groundwork for DiDo's first test trades.

## [0.45.0] - 2026-11-09

- The chart and the trades list now stick together as one window: move or
  resize one and the other follows, edges and corners aligned.
- A small link button between them unlinks the two to move them
  separately; drag the list back under the chart and it snaps into place.
- Drag the line between the chart and the list to give either more room.

## [0.44.0] - 2026-11-09

- The trades panel now resizes from its corners, just like the chart.
  Pull it up to open the full list, the chart moves up with it.

## [0.43.0] - 2026-11-07

- Sharper window controls: crisp glass dots and symbols at every screen
  density.
- The chart and the trades list now open at the same size, move together
  smoothly, and never cover each other.

## [0.42.0] - 2026-11-06

- Cleaner window controls on the chart and panels: three small dots that
  show their symbols when you point at the title bar, with a tooltip that
  names each one and its keyboard shortcut.

## [0.41.0] - 2026-11-06

- DiDo shows a token's live buys and sells under the chart: a slim strip by
  default that grows into a full list, or folds away. Buys in green, sells
  in red, like the candles.
- Big buys and sells are flagged as they land, even with the list folded.
- The live trades refresh in the background and give way to whatever you
  load yourself, so charts and searches stay quick and the free data
  allowance is never used up by the trades alone.
- Each trade shows the wallet behind it and its role on the holder map;
  click a trade to find that wallet on the map, or open its transaction on
  the chain's block explorer.
- Clearer window buttons on the chart and panels: full screen, minimise,
  size and close are now easy-to-read icons with plain-word tooltips.

## [0.40.1] - 2026-11-05

- Tokens that trade against another token now show their real price and
  market cap, live, instead of a stale price from a nearly empty pool.

## [0.40.0] - 2026-10-30

- Drag the chart's price scale up or down to stretch or squeeze the price,
  and drag the time axis left or right to show more or fewer candles, like
  on the big screeners. Double-click either one to reset it.
- Candles now have soft green and red tints, so rising and falling moves
  read at a glance.
- Your own buys and sells made in DiDo show on the chart as small green and
  red markers at the price you filled, once you are signed in; hover the
  candle to see the amount.

## [0.39.0] - 2026-10-30

- The DiDo chart is easier to read: wider, sharper candles sized to the
  chart's width, a price scale that gives the candles the full height, round
  price labels and finer date marks.
- Rising candles are solid ink and falling ones faded, so the direction of
  each candle shows at a glance.
- A far-away price target no longer disappears from the chart; it waits as
  an arrow on the price rail.

## [0.38.0] - 2026-10-30

- The DiDo chart now loads a token's older history as you scroll or zoom
  back, like DexScreener, instead of stopping after a few weeks.
- New 1d timeframe (key 5) for seeing a token's whole life at a glance.
- Solana tokens chart back years; on other chains the chart currently
  reaches about six months back and says where its history ends.

## [0.37.0] - 2026-10-29

- Quai Network tokens open in DiDo: search by contract address or name, with
  chart, score, holder map, live price and watchlist.

## [0.36.0] - 2026-10-29

- On a token you hold, DiDo shows your position on the trade bar: what it
  is worth, and with a one-time sign-in (a message, no transaction) your
  profit or loss on what you bought in DiDo.
- Press `p` for the position card: where your entry sat on the engine's
  plan, the distance to the sell level, and one-tap sells.
- Bought elsewhere? Set your own entry price; DiDo marks it as yours and
  never guesses one.
- A "details" switch shows the route, slippage, price impact, network fee
  and how the quote compares to the market, and your fills; DiDo remembers
  your choice, your horizon and your last amount.

## [0.35.0] - 2026-10-29

- The trade bar is ready for Solana and Robinhood Chain tokens. It shows
  only where trading is switched on, and is not live yet.

## [0.34.1] - 2026-10-29

- The wallet pane lists fake airdrop and honeypot tokens it left out of the
  total as "not counted", by name.

## [0.34.0] - 2026-10-14

- DiDo gets a trade bar: connect your own wallet and buy or sell the token
  on screen (keys `b` / `v`), with the engine's plan beside the quote.
- Every quote and transaction is checked on the page before your wallet is
  asked to sign: the amount you chose, what you pay with and what you get.
  A mismatch is refused and nothing is signed.
- After a buy, DiDo tells you where it sat on the engine's plan.
- Trading appears only where it is switched on; it is not live yet.

## [0.33.0] - 2026-10-14

- Groundwork for trading in DiDo: your wallet will connect directly, and
  DiDo checks every transaction itself before your wallet is asked to sign.
  Nothing changes on the page yet.

## [0.32.0] - 2026-10-13

- The chart can be resized from any of its four corners, so it stays easy
  to resize wherever you put it.
- The chart's prices, times, labels and readouts are larger and easier
  to read.

## [0.31.2] - 2026-10-13

- The glass figures beside the start page's board are gone; the calmer
  motion stays.

## [0.31.1] - 2026-10-13

- The glass figures on the start page are clearer and quieter, like a
  small piece of glass set into the page.

## [0.31.0] - 2026-10-13

- The start page moves more calmly: the trending row scrolls slower and the
  token field drifts more gently.
- Two small glass DigitalDon figures now sit in the start page's margins on
  wide screens.

## [0.30.0] - 2026-10-13

- The top-left corner now reads **DiDo**, the platform's name, next to the
  logo.
- On the start page, a small glass globe in the bottom-left corner opens
  into DigitalDon's website, X, Telegram, GitHub, docs and token listing
  when you point at it (tap on phones).

## [0.29.0] - 2026-10-12

- The chart can switch between price and market cap.
- The trending row shows just each token's ticker and its move; hover a
  token for the details.

## [0.28.0] - 2026-10-12

- The start page's filters can show established projects and small ones
  apart; both show together by default.
- The trending row above the field is slimmer and quieter, so the field
  stands out.

## [0.27.0] - 2026-10-12

- The watchlist shows each token's logo next to its name.
- The start page's field loads under the same DigitalDon mark as the holder
  map, filling as it reads.

## [0.26.1] - 2026-10-12

- The start page is centred and symmetric on every screen.
- The trending row reliably starts moving again once you move the mouse
  away from it.

## [0.26.0] - 2026-10-12

- DiDo's start page is one clean screen: the search in the top bar, a
  trending row over the field, your watchlist and your recent tokens in two
  rows under it.
- The trending row moves on its own like a ticker; point at it to stop it
  and scroll with the mouse wheel to look through it. Every row scrolls with
  the wheel.

## [0.25.2] - 2026-10-12

- The holder map behind the terminal is calmer: zooming into a group,
  dragging or clicking now settles quickly and then stays perfectly still.
- Zoom glides smoothly toward the cursor instead of jumping in steps.

## [0.25.1] - 2026-10-12

- Scroll with the mouse wheel over your recent tokens to run through them.
- The trail of tokens you visited now shows only while you look at a token.

## [0.25.0] - 2026-10-12

- DiDo's start page is now one calm stage: the field of every token we read,
  or the picks as cards, switched from one floating control. Nothing on the
  page moves while it loads, and the whole home fits your screen, phone or
  desktop.
- Scroll with the mouse to zoom into the field.
- Your watchlist and recent tokens sit under the stage with their logos,
  live prices and what to do now.
- The greeting now says the state of the day in a plain sentence.

## [0.24.1] - 2026-10-12

- The start page's field now shows every token we read by default, with the
  picks highlighted among them. Hover any bubble to see why it was or was
  not picked. "The board" still shows the picks alone.

## [0.24.0] - 2026-10-12

- The start page has a chain filter: show only Solana, only EVM chains, or
  pick chains one by one. The picks, the busiest tokens, the groups' calls
  and the field follow it, and your choice is remembered on this device.
  Your watchlist and recent tokens always show in full.

## [0.23.0] - 2026-10-11

- The start page and its field show a new kind of pick, "at support": tokens
  resting on a support zone with a wide room to their sell level, marked with
  a dashed ring and their score.
- Highlighted tokens are now always drawn larger than every other bubble in
  the field.
- When the share held by a token's ten largest holders is an estimate, the
  start page says "at most".

## [0.22.2] - 2026-10-11

- The token bubble that travels from a wallet to the loading screen now
  has clean, sharp edges.

## [0.22.1] - 2026-10-11

- The holder map shows every wallet of a connected group, including those
  ranked below the top holders, marked with a dotted ring.

## [0.22.0] - 2026-10-11

- DiDo's trail stays a compact pill on long journeys: it shows where you
  are and the step before, and opens to the whole way on hover, with
  arrows to slide through a long one. It no longer runs under the chart.

## [0.21.1] - 2026-10-11

- Opening a token from a wallet now shows a tidy loading screen: the
  token's logo with the progress and phase beneath it, instead of the logo
  sitting over the loader.
- When holder data cannot be loaded, DiDo now says so instead of staying
  on the loading screen.

## [0.21.0] - 2026-10-11

- On DiDo's home garden, clicking a token bubble opens a small menu with
  "scan token" and "look closer", so a token can be scanned straight from
  the field without zooming in first.

## [0.20.0] - 2026-10-11

- A wallet in DiDo now shows its bubbles right in the wallet panel, with the
  map still beside it.
- "Full view" on the bubbles' corner opens them over the whole screen, and
  the same chip takes you back to the map.

## [0.19.0] - 2026-10-11

- New "running hot" shelf on the start page: solid tokens trading busier
  than their usual hour right now, refreshed live. It shows trading activity,
  not a buy call.
- The start page explains three new reasons a token was left out: almost no
  sells, far more traded than its pool can take, or too few trades.

## [0.18.0] - 2026-10-11

- Opening a wallet in DiDo now shows it as bubbles in the holder map's glass:
  one bubble per holding, sized by its share, grouped by chain, with the
  list beside it. The bar on the wallet's edge shows the chain split and
  folds the bubbles away.
- Click any holding, bubble or row, for a menu that scans that token,
  highlights it, filters to its chain or copies its contract.
- Whatever you pick glides into the middle and becomes the next view, and a
  trail at the bottom of the screen takes you back to any token or wallet
  you visited.

## [0.17.1] - 2026-10-11

- The start page says which safety check a left-out token could not finish.
- The security facts at the top of a token now appear (they had no data
  before).

## [0.17.0] - 2026-10-09

- On DiDo's start page you can now zoom into the field of tokens: click to
  look closer, drag to move, pinch on a phone. Closer in, each token shows
  its name, its entry range and where the price sits; closest, it shows the
  shape of its holders.
- Click a token once to look at it, twice to open it.
- The back button now returns from a token to the start page.

## [0.16.0] - 2026-10-09

- DiDo's start page now opens on a living field of every token the engine
  checked: tokens at their entry glow, the rest show why they were left out.
  Point at one to see it, click to open it.
- The familiar cards sit one scroll below the field, and you can choose
  whether DiDo opens on the field or on the cards.

## [0.15.1] - 2026-10-09

- When no token is at its entry, the start page now says so plainly and shows
  how many tokens were checked and when the next check runs.

## [0.15.0] - 2026-10-08

- DiDo's start page now opens with the tokens sitting at their entry right
  now, picked by the DigitalDon engine every few hours, with each card
  showing the entry zone, the price and the sell level on one line.
- A second row shows tokens just above their entry, so you can wait for a
  dip. Nothing on these rows is paid for.

## [0.14.1] - 2026-10-08

- The DigitalDon logo at the top left of the terminal now takes you back to
  the terminal's start page with the trending tokens, instead of opening the
  website.

## [0.14.0] - 2026-10-05

- Tokens that trade only in less common pairings, for example against a
  tokenized stock or another coin instead of SOL or a stablecoin, now get a
  full score, chart and trade plan. They used to stop at "not enough chart
  history" even after days of active trading.

## [0.13.0] - 2026-10-04

- DiDo opens on a welcome: your watchlist with what to do on each token,
  the tokens you opened last, and the tokens the DigitalDon bot's groups
  called most in the last 24 hours, with the move since the first call.
  One click opens any of them.
- Over a token, opening the empty search lists your recent tokens.
- Fixed: the copy button beside a token's name now copies its contract
  address.

## [0.12.1] - 2026-10-04

- The links window shows only the project's own links, exactly as the
  project lists them: its order, its button names, no empty slots.
- Keyboard focus stays on the map when it finishes loading.

## [0.12.0] - 2026-10-04

- The wallet pane shows holdings and totals sooner; profit and loss fill in a
  moment later.

## [0.11.0] - 2026-10-04

- A links button next to the token's name opens the project's own links
  (website, X, Telegram, Discord, docs) in a small window, showing where
  each one goes before you click. Press `L` to open it.
- The window also says which basic links a project does not list.

## [0.10.2] - 2026-10-04

- The top bar's token pill now reads: logo, token name, ticker, chain, copy
  button.

## [0.10.1] - 2026-10-04

- On the start screen the search sits large in the middle again; after
  your first search it moves up into the top bar.

## [0.10.0] - 2026-10-04

- The search bar now sits in the middle of the top bar, always ready: it
  widens when you point at it or press `/`.
- DiDo is dark only now.
- A copy button next to the token's name copies its contract address, to
  pass it on.

## [0.9.0] - 2026-10-04

- The background water now flows smoothly instead of stepping.
- The top bar is frosted glass, with the background running on under it.
- The token's logo now sits in the top bar next to its ticker.
- A wallet's menu on the map no longer closes by itself when the clusters finish loading.

## [0.8.0] - 2026-10-03

- The terminal's background is now soft water behind frosted glass, tinted
  in the colours of the token you are looking at (taken from its logo).
- Moving the mouse sets the water rippling, gently.

## [0.7.0] - 2026-10-03

- While a token's clusters are being mapped, the terminal shows what it is
  doing and how far it has got, with a progress bar.
- Click any bubble on the map for a small menu: the wallet's details, its
  cluster, and an option to scan the wallet.

## [0.6.0] - 2026-10-03

- **Holder maps appear in seconds.** The terminal shows a token's top
  holders right away and gathers them into clusters as soon as those are
  mapped, with a counter while it works.
- A token opened recently shows its cluster map instantly, labelled with how
  old it is, while a fresh one loads behind it.
- Holder maps on tokens with many holders no longer stop at "timed out"
  while the scan is still finishing.

## [0.5.1] - 2026-10-02

- The holder map's cluster menu is labelled "Cluster" next to the token's
  name, and when folded it keeps that top card, with the number of groups,
  instead of shrinking to a small chip.

## [0.5.0] - 2026-10-02

- **Price, 24h change, market cap, liquidity and volume now sit next to
  the token's name** at the top, always in view, whether the chart is open,
  folded or moved.
- The holder map's group menu can be folded to a small chip, like the chart.

## [0.4.2] - 2026-10-02

- On the field, a cluster's detail panel is now only as tall as its content.

## [0.4.1] - 2026-10-02

- The holder map on the field has a new glass look, with each cluster's
  wallets melted into one liquid shape.

## [0.4.0] - 2026-10-02

- Fixed the holder map sometimes reading "not live" right after the terminal
  was updated, even though it was available.
- The chart and the rest of the terminal are usable while the holder map is
  still loading, instead of waiting behind it.
- The holder map makes room for the chart, the watchlist and an open wallet:
  bubbles arrange themselves around the panels instead of hiding behind them.
- Smoother all round: dragging panels, hovering and panning the chart, and
  the holder map settling now run at a steady frame rate, and panels ease in
  when they open.
- **Arrange the terminal your way:** drag the chart, the watchlist or a
  wallet by its title bar to anywhere on screen. Your layout is remembered;
  double-click a title bar (or press 0) to put things back.

## [0.3.0] - 2026-10-02

- **New look:** the terminal now has the same glass design as the analyzer.
- **Watchlist in the terminal:** star any token and see, at a glance, which
  ones are in their buy zone, waiting for a dip, under the zone or showing no
  buy signal. Lists shared from the analyzer open here too.
- **Open any holder's wallet:** on the holder map, an EVM wallet opens beside
  the map with its whole portfolio across chains, and any token it holds
  opens as its own terminal. The browser's back button retraces the path.

## [0.2.3] - 2026-10-01

- Holder map: on clusters that hold project treasury, the "team supply"
  label no longer overlaps the cluster's percentage.

## [0.2.2] - 2026-09-28

- Cleaner error text when a token cannot be found.

## [0.2.1] - 2026-09-28

- A pasted or linked contract address now always opens that token, not the
  token it is paired against in its deepest pool.

## [0.2.0] - 2026-09-18

- The funding replay strip is hidden in the terminal, to leave the bottom
  of the field free for the upcoming trade bar. Wallet funding times remain
  visible as the rug along the bottom of the chart, against price and time.

## [0.1.0] - 2026-09-18

- DiDo, the DigitalDon terminal, is a new product: the wallet cluster map
  fills the whole page and everything else sits on top of it, with the same
  dossier, replay and keyboard shortcuts as the analyzer.
- A chart docked over the map shows all four plan bands (short-term entry
  and exit, long-term entry and target) switchable from the legend, plus
  volume, optional 20/50 EMAs and funding times of mapped wallets. It zooms,
  pans, measures moves between two points, resizes or folds away, and
  becomes a sheet on phones.
- A security strip shows honeypot, mint, freeze, owner and tax checks;
  missing data reads as missing, never as safe. Live price refreshes every
  30 s with a status dot, and a $DON house-policy badge appears when it
  applies.
- Every view is a link: the token, a search, the timeframe and chart size
  all live in the URL. Arc is supported from launch.
