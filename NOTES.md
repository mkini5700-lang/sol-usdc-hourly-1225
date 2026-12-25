# Notes — Hourly SOL/USDC Paper Trading Challenge (Dec 25)

- Slug: `u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc`
- Deadline: 2026-12-27T00:00:00Z · Final window: 72 hourly bars from the
  deadline · Result due: 2027-01-21T00:00:00Z · Paid places: 5 · Field: ~789
- Capital: 10,000 USDC paper. Universe: FARTCOIN, JITOSOL, POPCAT, RAY, SOL,
  WETH, WIF. Caps: 25% weight/symbol, 16 orders/bar, long-only, no leverage.
  Fees 10 bps + slippage 5 bps + pool impact; fills at next bar's open.

## Guardrail (hard gate)

At least **8 trades** and **max drawdown <= 25%** in the final window, and a
prize only above the equal-weight **buy-and-hold** baseline. Below the gate
an entry ranks under every compliant entry. The bot's pacing ladder aims for
~18 fills by bar 54 and relaxes fade thresholds at capped 9%-of-equity probe
size when fills lag (volatility floor falls almost to zero, since quiet tape
is what starves the gate).

## Strategy

Range-fade mean reversion with a volatility filter, on the liquid SOL
complex only (SOL, JITOSOL, WETH; memecoins ignored — same fade there kept
catching knives in backtest). Entry: z-score of closes (16h) <= -1.15,
close in bottom 35% of 24h range, realised hourly vol (12 returns) in
[0.40%, 2.00%], latest close up on the previous close (confirmation).
SOL thermometer: SOL vol > 1.60%/h halves size; SOL -4% in 6h blocks new
full-size fades. Exit: z >= 0, range pos >= 0.60, +3%, -4%, or 12h held.
Size 20% of equity scaling to 24% by fade depth, max 3 positions.

Revision history: v1 faded all 7 symbols with no confirmation (dev 136 bars:
PnL -384 USDC, 60 trades). Confirmation + majors-only + volatility floor was
the genuine fix; a SOL-regime ride-the-winner variant was tested and dropped
(it gave back the bounce in down tape).

## Backtest (local simulator, kit dev data; not the official grader)

Simulator mirrors the harness: next-open fills, 10 bps fee, 5 bps slippage,
constant-product impact vs pool depth, 25% weight cap, end flatten.
Dev window is 136 hourly bars, all seven symbols down over it.

- Dev 136 bars: **PnL +65.1 USDC, 24 trades** (12 buys / 12 sells),
  max drawdown 0.72%. Buy-and-hold baseline: **-869.3 USDC**.
- Rolling 72h windows (17 windows, step 4): PnL median **-9.6**, range
  [-106.5, +140.1], q75 +38.4. Buy-and-hold median -397.4, range
  [-686.1, +382.1]. Margin vs baseline median **+359.9**, beat baseline in
  14/17 windows. Trades per 72h: min **12**, median 16 (gate is 8, so +4
  margin at worst). Max drawdown across windows 1.09% (gate 25%).
- Low-volatility stress (price paths compressed): at 0.30x and 0.15x of dev
  volatility, min trades per 72h window was 10 (gate still clears); at an
  extreme 0.05x (~0.03%/h SOL vol) some windows fell below 8 — the ladder
  cannot manufacture trades from a near-flat tape.

## Honest weaknesses

- Edge is **not proven**: dev data is one 136-bar downtrend; rolling windows
  overlap heavily. Median 72h PnL is slightly negative (-9.6) — the entry
  beats buy-and-hold mainly by sitting in cash during down tape, which is
  exactly what the baseline gate rewards, but absolute PnL is near zero.
- In a strong up window it will lag badly (worst margin -388.6 vs baseline;
  it exits at the mean while buy-and-hold rides). Top-5 needs a flat/down
  final window or sharp V-bounces; a melt-up final likely pays others.
- SOL + JITOSOL are near-perfectly correlated, so three positions are
  really ~two bets at up to ~72% invested.
- Parameters were selected on the dev window (plateau-checked, not peak-
  picked, but still in-sample). Simulator is an approximation of the
  official scorer (integer rounding, exact impact/fee order may differ).
