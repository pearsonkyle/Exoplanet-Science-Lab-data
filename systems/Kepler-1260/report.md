# Kepler-1260

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271759028 | 2 | 2 min | 36,545 | 2460507 to 2460559 |
| Kepler | kplr007047207 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1260 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 13.3) | — | 0.01209 +0.00047 −0.00045 | 89.43 +0.40 −0.53 | 0.222 +0.188 −0.150 | 22.07 +1.09 −1.25 | 6.459 +0.233 −0.257 | 146 +12 −11 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455697.93908 ± 0.0055, P 19.1184661 ± 0.000249 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1260 b folded, Kepler](figures/Kepler-1260_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1260 b subtracted; 36,392 points over 52.6539 d, white noise 25820 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.41623 d | 14460 | 0.969 | 5.624 | 5 | candidate |
| 12.99229 d | 13900 | 1.13 | 5.56 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.167131 d | 8095 | 0.489 | 5.317 | 24 | candidate |
| 0.9744728 d | 6801 | 0.311 | 5.239 | 52 | candidate |
| 12.2916 d | 11970 | 1.05 | 5.152 | 5 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1260 b subtracted; 64,572 points over 1459.45 d, white noise 282.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.99042 d | 189.3 | 1.62 | 5.921 | 30 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 19, 6.5σ; another planet's transit or a gap's edge?)) |
| 4.828907 d | 90.61 | 0.699 | 5.588 | 0 |  (0 transits with data) |
| 9.505163 d | 102.3 | 1.02 | 5.396 | 12 | alias |
| 2.469408 d | 64.39 | 0.651 | 5.366 | 0 |  (0 transits with data) |
| 3.615607 d | 44.02 | 1.97 | 5.269 | 370 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

