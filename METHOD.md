# Method

## Forecast

```
forecast = 0.95 * P * (1 + 0.10 * r24) + 0.05 * mean24h
```

rounded to the nearest $100. Target: BTC/USD at **21:00 WIB (14:00 UTC),
5 Dec 2026**.

## Data

- 721 Kraken BTC/USD hourly closes embedded in `main.py` (720 hourly
  intervals = 30 days, ending with the 06:00 UTC close on 4 Dec 2026).
- Kraken ticker at data time: $51,819 (used only for the "Now $51,819"
  phrase; the last hourly close P is $51,800).
- No network access at run time; the sandbox grader runs offline.

## Inputs computed from the data

| Quantity | Value |
| --- | --- |
| P (last close) | $51,800 |
| r24 (24h return) | -8.96% |
| r7 (7-day return) | -15.95% |
| mean24h (mean of last 24 closes) | $52,809 |
| low30 (30-day low) | $51,275.40 |
| 30-day high | $80,645.50 |
| Raw forecast | $51,409 → **$51,400** |
| Gap P − forecast | $400 |
| Down void (low30 × 0.955, nearest $1,000) | $49,000 |
| Up void (mean24h × 1.04, nearest $1,000) | $55,000 |

## Gate forecaster — honest walk-forward result

Walk-forward test, 32-hour horizon, 250 days of hourly data
(1,442 windows), MAE against persistence and mean-reversion:

- **No method beat persistence in all three regimes (up / down /
  sideways).** Over a 32-hour horizon BTC is close to a random walk and
  persistence is the MAE champion.
- The blend used here is **statistically equivalent to persistence in
  every regime**: MAE differences under 2% on both train and validation,
  winning in 2/3 regimes on train and 0/3 on validation — all within
  noise.
- This competition does **not** score price accuracy — the judge scores
  the text only. So the number used is a persistence anchor plus a small,
  documented tilt: the best available number according to the benchmark
  itself. **No claim is made that this method beats persistence.**

## Duel pairwise (judge proxy: free DeepSeek via 100milionseek — the real
## GLM-5.3-flash judge was unavailable: OpenRouter 402, Dahl 402)

Mock target (strong): "BTC $52,300 at 21:00 WIB, 5 Dec 2026. BTC held
$51,300 twice this week while spot ETF inflows resumed and funding turned
neutral; the -16% weekly washout has flushed leverage. A close above
$54,000 confirms the bounce; losing $51,000 voids it."

| Matchup | Result |
| --- | --- |
| vs mock_strong, mine-first | WIN, margin 3 (judge: explicit evidence→number path; mock never shows why $52,300) |
| vs mock_strong, mock-first | WIN, margin 3 |
| vs mock_weak, mine-first | WIN, margin 5 |

**Duel gate PASSED: won both orderings vs the strong mock.** Entry text v1
is FINAL and must not be changed.
