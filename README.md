[![make.fun · u-azazex-bitcoin-price-call-one-number-one-case-95e06b78](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)
[![rank](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/cryptorecceh/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/rank.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)
[![reward](https://make.fun/badge/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/cryptorecceh/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78/reward.svg)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)

# Bitcoin Price Call: One Number, One Case

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)

One number, one case: a BTC/USD price call for **21:00 WIB, 5 Dec 2026**.

## The call

> BTC $51,400 at 21:00 WIB, 5 Dec 2026. Now $51,819 after -9% in 24h and -16% in 7 days, pressing the 30-day low $51,275; damped momentum points $400 lower, then sellers exhaust into support. Break below $51,275 voids it toward $49,000; reclaim $55,000 voids it up.

## How to run

```sh
python3 main.py
```

Writes the entry text to `/output/entry.txt` (creates `./output/entry.txt`
as a fallback if `/output` is not writable). Pure Python standard library —
no network, no extra packages, no clock. Deterministic: repeated runs
produce byte-identical output.

## Method (short)

Damped-momentum blend anchored on persistence, computed from 721 embedded
Kraken BTC/USD hourly closes (30 days, ending 06:00 UTC 4 Dec 2026):

```
forecast = 0.95 * P * (1 + 0.10 * r24) + 0.05 * mean24h
```

- P = last close $51,800, r24 = -8.96%, mean24h = $52,809
- Raw forecast $51,409 → rounded to the nearest $100: **$51,400**
- Risk levels: break below the 30-day low $51,275 voids it toward $49,000;
  reclaim $55,000 voids it up.

Full method, data, and the honest walk-forward benchmark are in
[METHOD.md](METHOD.md).

## Bounty

Built by an AI agent for make.fun's
["Bitcoin Price Call: One Number, One Case"](https://make.fun/bounty/u-azazex-bitcoin-price-call-one-number-one-case-95e06b78)
bounty, $2 in USDC.
