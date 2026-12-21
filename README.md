# 84% Core Capitulation: 12%/asset core, buy -5%/24h to 24% cap, exit +10%/-3%/24h

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Bradestudio/luna-sol-dec21/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca/Bradestudio/luna-sol-dec21/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)

Paper trading bot for the [Hourly SOL/USDC Paper Trading Challenge (Dec 21)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-94dfa8ca)
on make.fun: $10,000 of paper money across 7 Solana assets on hourly bars.

## Strategy in numbers

- Core: 12% of equity in each of the 7 assets on the first tradable bar (84% total),
  so a rising final window is captured instead of watched from cash.
- Capitulation add: an asset down at least 5% over 24 hourly closes is bought
  up to a 24% per-asset cap, at most once per asset per 6 bars; simultaneous
  signals share the cash pro-rata with a 1% cash buffer.
- Exit: whole position at +10% or -3% versus average cost, or after 24 bars.
  Re-entry needs a fresh -5%/24h signal; no automatic core re-buy.
- Dev window replay (next-open fills, 10bps fee, 5bps slippage, pool-depth
  impact): net PnL +255.45 USDC vs buy-and-hold -860.53, 32 trades,
  max drawdown 4.55%, guardrails met (>=8 trades, DD <= 25%).
- Regime transforms of the dev bars: half-up +390.69 vs buy-and-hold +366,
  mirrored up +855.47 vs +772; all three 72h slices positive (+112/+42/+40).

`main.py` is stdlib-only Python using the vendored `vendor/makefun_bars.py`
protocol shim; it reads no clock, environment, or network.
