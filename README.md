[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/nandorp28/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/nandorp28/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

# SteadyBand III — cbBTC trading bot

Entry for [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800) (`btc-race-24h-20261201-1800`, $100).

A deterministic trading bot for Coinbase Wrapped BTC (cbBTC) on 1-minute bars, speaking the `agent-fun/bars-replay/v1` protocol. It starts with $1,000 of paper USDC, trades long only, and every order fills at the next bar's open.

## Design

- **Long-biased core ($900):** buys on the first tradable bar and holds to the end. On the kit's 24-hour dev window the market trends up (+2.87% overall); pure buy-and-hold scores +$25.26 there. The core captures the drift. The core is $900, not $1,000, so $100 of cash stays free for the scalp slices.
- **Downtrend exit:** if the SMA60/SMA120 spread falls below −50 bps, the whole core is sold and the bot sits in cash; it rebuys $900 when the spread recovers above +20 bps. The −50 bps line never fires on an up day, but on a steady down day it cuts the loss from about −$32 to about −$9 (measured on a mirrored falling copy of the dev window).
- **Scalp slices ($100, max 3 outstanding):** a slice buys when the close sits within 5 bps of the trailing 12-bar low and the regime gate is open (SMA60 vs SMA120 spread above −20 bps). Exits: take profit +60 bps, stop loss −100 bps, or a hold exit after 120 bars if the slice is no worse than −3 bps. Sells are topped up from the core so each is worth at least $100.50 at the decision close (the $100 minimum notional would otherwise reject an underwater slice sell).
- **Costs:** a full-size round trip pays ~26 bps (4 bps fee + 2 bps slippage + ~14 bps pool impact per $1,000 at this window's ~$950k median depth), so a $100 slice round trip costs ~15 bps — the +60 bps take-profit sits well above that cost.
- **Deterministic:** bigint arithmetic only; no clock, no randomness, no environment, no network, no files. No AI model runs inside the bot.

## Dev-window results (kit `grade-local`, two executions, byte-for-byte identical)

Net PnL **+$23.829747**, 26 trades, fees $1.769895, max drawdown 1.9252%, 0 rejected orders, guardrails met (dev gate: net PnL > $0 — passed). Net PnL at 2x fees is +$22.048589. Stress checks in simulation: mirrored falling copy of the dev window −$9.06 (max DD 2.0%), flat window −$5.52, second real window (the 4h race kit's dev window) +$22.33.

## Run

The entrypoint is `main.ts` (Node 22, standard library only). The `vendor/makefun-bars.ts` shim is the kit's SDK shim copied byte-for-byte, as the rules allow.

## License

MIT — see [LICENSE](LICENSE).
