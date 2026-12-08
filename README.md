# The Daily Solana Research Formula

A practical AI workflow formula that automates daily Solana market research
and alerting, written for the make.fun bounty of the same name.

The formula runs at 06:00 UTC daily in four ordered steps: pull named data
sources (Jupiter price API, Helius webhooks, Birdeye, DexScreener,
Binance/Bybit funding), score each signal 0–10 against real thresholds
(SOL move >3% in 1h with volume >2x the 30-day median, funding beyond
±0.05%/8h, whale inflow >$1M), alert only when the score clears the bar
(Telegram #sol-alerts, one alert per trigger per 6h, 08:00 UTC digest), and
handle missing data safely (retry 3x with 60s backoff, page on-call and
freeze alerts if two feeds are down, cache the last good snapshot, cap API
calls at 500/day).

`main.py` (Python 3.13, standard library only, deterministic, no network)
writes the formula to `entry.txt` in the output directory.
