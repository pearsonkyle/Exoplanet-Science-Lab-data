# Kepler-1148

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159581434 | 3 | 2 min | 47,913 | 2460480 to 2460559 |
| Kepler | kplr009278725 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1148 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 1198 | folded (SNR 36.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1297 transits folded at one period: T0 2455694.26599 ± 0.00106, P 1.1044630 ± 0.00000278 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1148 b subtracted; 47,646 points over 79.3182 d, white noise 25790 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5293402 d | 5090 | 0.234 | 5.316 | 127 | alias |
| 0.6849723 d | 5053 | 0.307 | 5.297 | 97 | candidate |
| 2.006591 d | 7958 | 0.371 | 5.217 | 32 | candidate |
| 36.19223 d | 12930 | 2.69 | 5.174 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.152062 d | 5238 | 0.43 | 5.119 | 61 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1148 b subtracted; 64,565 points over 1459.45 d, white noise 442.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.76173 d | 355.4 | 5 | 8.343 | 17 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 6.1σ; odd/even depths differ by 6.2σ (674 and 139 ppm): an eclipsing binary at 153.5235 d?) |
| 38.37173 d | 176.8 | 7.33 | 7.694 | 34 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 15.3σ; another planet's transit or a gap's edge?)) |
| 8.216833 d | 171.3 | 1.79 | 7.571 | 159 | threshold |
| 1.036904 d | 27.19 | 7.57 | 7.397 | 1302 | unstable (inconsistent depths: χ²/dof 1.5) |
| 0.5708032 d | 28.09 | 3.07 | 6.007 | 2336 | alias (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

