# Kepler-1134

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006962109 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1134 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 66 | folded (SNR 22.4) | — | 0.02780 +0.00092 −0.00093 | 88.85 +0.21 −0.21 | 0.658 +0.063 −0.075 | 32.98 +2.69 −2.46 | 3.126 +0.090 −0.073 | 773 +52 −51 | ok, 64 windows |

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455802.52370 ± 0.00265, P 17.1326662 ± 0.000127 d, 679 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1134 b folded, Kepler](figures/Kepler-1134_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1134 b subtracted; 54,799 points over 1238.54 d, white noise 543.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.596292 d | 270 | 0.477 | 5.713 | 0 |  (0 transits with data) |
| 33.23032 d | 409.8 | 1.06 | 5.689 | 5 | candidate |
| 15.28803 d | 254.2 | 1.19 | 5.472 | 30 | candidate |
| 2.323364 d | 165.2 | 0.393 | 5.319 | 0 |  (0 transits with data) |
| 10.55523 d | 180.9 | 1.43 | 5.3 | 97 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

