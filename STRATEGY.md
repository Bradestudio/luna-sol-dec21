# Strategy notes

Built from the diagnosis of our 20 Dec entry (14% core, exit +4%/-3.5%):
dev +558 USDC, but on a mirrored up-market transform only +199 vs
buy-and-hold +772 — it would fail this bounty's beat-buy-and-hold prize
gate in a rising 72h final window. Variants replayed on this kit's dev
bars (next-open fills, 10bps fee, 5bps slippage, pool-depth impact;
the replay reproduces the 20 Dec entry's +558.46 exactly), on 72h
slices, and on half-down / half-up / mirrored transforms:

- Raising the core 2% -> 12% per asset (84% total) and widening the
  take +4% -> +10% with a tighter -3% stop: dev +255.45 vs buy-and-hold
  -860.53, and the only family that beat buy-and-hold on every regime
  transform (half-up +390.69 vs +366, mirrored +855.47 vs +772).
- Core 14% also beat buy-and-hold everywhere but dev fell to +162 and
  the half-down slice to -255; core 8-10% kept more dev PnL yet lost
  to buy-and-hold in the mirrored window. 12% is the balance point;
  neighbours 11% and 13% stayed positive on dev and all 72h slices.
- Momentum adds (+3%/24h to cap), core re-buys after exits, and holding
  winners past the 24-bar age exit all hurt in every regime — cut.
- Capitulation add (-5%/24h to a 24% cap, 6-bar cooldown) kept from
  the 20 Dec entry: it is what lifts exposure after sell-offs without
  chasing strength.

Final parameters: core 12%/asset, dip -5%/24h to 24% cap, 6-bar buy
cooldown, exit +10%/-3%/24 bars, 500 bps max slippage, 1% cash buffer.
Dev replay: +255.45 USDC, 32 trades, 4.55% max drawdown; 72h slices
+112.03/+41.73/+40.08, all above the >=8-trade / <=25% DD guardrails.
