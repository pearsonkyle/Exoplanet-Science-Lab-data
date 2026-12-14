# Kepler-1290

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159450182 | 1 | 2 min | 14,663 | 2460480 to 2460506 |
| Kepler | kplr008025596 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1290 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 290 | folded (SNR 12.5) | — | 0.01368 +0.00067 −0.00063 | 87.94 +1.22 −1.02 | 0.381 +0.158 −0.224 | 10.54 +0.57 −0.65 | 3.174 +0.183 −0.178 | 187 +19 −17 | ok, 284 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 308 transits folded at one period: T0 2455694.67120 ± 0.00264, P 4.6950036 ± 0.0000294 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1290 b folded, Kepler](figures/Kepler-1290_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1290 b subtracted; 14,561 points over 26.4088 d, white noise 69650 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.559043 d | 55470 | 0.777 | 5.487 | 3 | candidate |
| 4.384014 d | 16620 | 3.1 | 5.088 | 6 | unstable |
| 3.907915 d | 28620 | 1.21 | 4.873 | 5 | alias |
| 1.95422 d | 16640 | 1.69 | 4.812 | 10 | candidate |
| 3.379915 d | 29280 | 0.794 | 4.718 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1290 b subtracted; 64,587 points over 1459.45 d, white noise 544.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.079673 d | 197 | 0.332 | 5.498 | 0 |  (0 transits with data) |
| 1.740642 d | 132.7 | 0.406 | 5.457 | 0 |  (0 transits with data) |
| 1.638627 d | 109.3 | 0.465 | 4.947 | 0 |  (0 transits with data) |
| 1.370502 d | 91.79 | 0.521 | 4.791 | 0 |  (0 transits with data) |
| 4.101571 d | 108 | 1.09 | 4.7 | 64 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

