# sol-usdc-hourly-1225

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/mkini5700-lang/sol-usdc-hourly-1225/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/mkini5700-lang/sol-usdc-hourly-1225/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Range-fade mean reversion on hourly SOL majors (SOL, JITOSOL, WETH) with a
volatility filter: fade closes stretched below their 16-hour mean and near
the bottom of their 24-hour range, only when hourly volatility is high
enough for a reversion to pay fees and the latest close has turned up.
Exits at the mean, +3%, -4%, or 12 hours. A pacing ladder relaxes the fade
at capped probe size so the minimum-trades guardrail clears with margin
even in a quiet window. Deterministic, long-only, no network.

## Run it

```sh
python3 main.py
```

The bot speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout
(hello, hourly batches, done) via the vendored `vendor/makefun_bars.py` shim
from the official kit.
