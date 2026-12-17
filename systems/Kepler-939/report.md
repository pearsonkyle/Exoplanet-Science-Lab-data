# Kepler-939

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010080248 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-939 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 91 | folded (SNR 12.1) | — | 0.01433 +0.00072 −0.00063 | 87.03 +0.60 −0.55 | 0.659 +0.075 −0.096 | 12.77 +1.05 −0.95 | 6.930 +0.305 −0.393 | 205 +21 −18 | ok, 91 windows |

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455690.11837 ± 0.00481, P 14.8788439 ± 0.00017 d, 190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-939 b folded, Kepler](figures/Kepler-939_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-939 b subtracted; 64,587 points over 1459.45 d, white noise 443.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.795242 d | 185.5 | 0.467 | 5.437 | 0 |  (0 transits with data) |
| 6.034155 d | 129.3 | 0.977 | 5.432 | 0 |  (0 transits with data) |
| 0.8444894 d | 99.69 | 0.231 | 5.416 | 0 |  (0 transits with data) |
| 1.735814 d | 64.29 | 1.14 | 5.404 | 235 | candidate |
| 12.16026 d | 149.6 | 1.46 | 5.261 | 93 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

