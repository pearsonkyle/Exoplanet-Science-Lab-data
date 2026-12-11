# Kepler-1048

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123408693 | 3 | 2 min | 48,740 | 2460313 to 2460533 |
| Kepler | kplr006665512 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1048 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 194 | folded (SNR 32.4) | — | 0.01958 +0.00030 −0.00029 | 89.89 +0.08 −0.12 | 0.029 +0.031 −0.020 | 15.22 +0.07 −0.04 | 3.542 +0.010 −0.016 | 383 +12 −11 | ok, 193 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 209 transits folded at one period: T0 2455695.35025 ± 0.00359, P 6.9209966 ± 0.000059 d, 362 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1048 b folded, Kepler](figures/Kepler-1048_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1048 b subtracted; 48,419 points over 220.278 d, white noise 15030 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.81436 d | 8112 | 0.755 | 5.658 | 6 | candidate |
| 13.09139 d | 6885 | 1.36 | 5.267 | 4 | alias |
| 3.622814 d | 5123 | 0.526 | 5.168 | 18 | candidate |
| 1.159537 d | 5043 | 0.166 | 5.155 | 58 | candidate |
| 0.507317 d | 992.1 | 1.79 | 5.003 | 135 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1048 b subtracted; 64,577 points over 1459.45 d, white noise 410.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.44391 d | 182.3 | 5.55 | 7.386 | 29 | threshold |
| 93.00321 d | 445.9 | 2.21 | 7.272 | 12 | threshold (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 12, 5.1σ; another planet's transit or a gap's edge?)) |
| 1.539115 d | 39.28 | 2.34 | 5.58 | 860 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.5442751 d | 42.59 | 0.68 | 5.531 | 0 |  (0 transits with data) |
| 0.5198688 d | 57.47 | 0.349 | 5.469 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

