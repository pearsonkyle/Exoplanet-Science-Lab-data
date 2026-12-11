# KIC 3558849

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003558849 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## KIC 3558849 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1 | 1 | 2.86 | 0.06839 +0.00126 −0.00125 | 89.86 +0.01 −0.01 | 0.821 +0.022 −0.026 | 327.55 +14.33 −16.47 | 21.120 +0.389 −0.352 | 4678 +175 −170 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![KIC 3558849 b folded, Kepler](figures/KIC_3558849_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** KIC 3558849 b subtracted; 51,621 points over 1459.45 d, white noise 257.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.62444 d | 133.7 | 5.04 | 6.485 | 20 | candidate |
| 80.68369 d | 187.9 | 2.56 | 5.546 | 14 | candidate |
| 15.48448 d | 132.7 | 1.06 | 5.501 | 12 | candidate |
| 27.33508 d | 103.8 | 3.02 | 5.485 | 39 | candidate |
| 26.98887 d | 105.2 | 3.05 | 5.477 | 38 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

