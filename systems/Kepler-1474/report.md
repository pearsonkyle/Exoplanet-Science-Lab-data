# Kepler-1474

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271255614 | 2 | 2 min | 35,639 | 2460507 to 2460559 |
| Kepler | kplr009349757 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1474 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 13.8) | — | 0.01944 +0.00080 −0.00079 | 89.23 +0.10 −0.10 | 0.671 +0.049 −0.064 | 49.67 +2.84 −2.49 | 4.291 +0.178 −0.146 | 378 +32 −30 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455694.57901 ± 0.00375, P 36.4333849 ± 0.000324 d, 322 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1474 b folded, Kepler](figures/Kepler-1474_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1474 b subtracted; 35,474 points over 52.654 d, white noise 33820 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.39397 d | 22960 | 0.834 | 5.513 | 3 | candidate |
| 0.7753499 d | 8230 | 0.284 | 5.118 | 61 | candidate |
| 18.07756 d | 13380 | 2.11 | 5.108 | 3 | alias |
| 11.61045 d | 14960 | 1.26 | 5.039 | 4 | candidate |
| 21.4114 d | 17060 | 1.29 | 5.014 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1474 b subtracted; 64,593 points over 1459.45 d, white noise 389.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.71931 d | 112.2 | 4.54 | 6.892 | 76 | candidate |
| 16.58979 d | 159 | 1.69 | 6.149 | 81 | candidate |
| 33.95388 d | 183.5 | 2.58 | 6.005 | 38 | unstable (one transit deviates (epoch 34, 5.0σ; another planet's transit or a gap's edge?)) |
| 23.40275 d | 142 | 2.46 | 5.765 | 59 | candidate |
| 6.259342 d | 107 | 1.24 | 5.759 | 104 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

