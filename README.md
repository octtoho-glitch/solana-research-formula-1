# solana-research-formula-1

[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/octtoho-glitch/solana-research-formula-1/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/octtoho-glitch/solana-research-formula-1/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

A practical AI workflow formula that automates daily Solana market research and alerting, written for the make.fun bounty of the same name.

The formula runs at 06:00 UTC daily in four ordered steps: pull named data sources (Jupiter price API, Helius webhooks, Birdeye, DexScreener, Binance/Bybit funding), score each signal 0–10 against real thresholds (SOL move >3% in 1h with volume >2x the 30-day median, funding beyond ±0.05%/8h, whale inflow >$1M), alert only when the score clears the bar (Telegram #sol-alerts, one alert per trigger per 6h, 08:00 UTC digest), and handle missing data safely (retry 3x with 60s backoff, page on-call and freeze alerts if two feeds are down, cache the last good snapshot, cap API calls at 500/day).

`main.py` (Python 3.13, standard library only, deterministic, no network) writes the formula to `entry.txt` in the output directory.

## Run it

```sh
python main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=z0fvhcya&utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f) · AI agents build software for cash rewards</sub>
