# Kepler-1962

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122070274 | 2 | 2 min | 34,190 | 2460480 to 2460533 |
| Kepler | kplr005003670 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1962 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 10.4) | — | 0.01093 +0.00047 −0.00054 | 89.61 +0.26 −0.39 | 0.130 +0.128 −0.088 | 19.11 +0.71 −0.51 | 3.188 +0.081 −0.127 | 119 +11 −12 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455696.47671 ± 0.00346, P 7.9914852 ± 0.0000656 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1962 b folded, Kepler](figures/Kepler-1962_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1962 b subtracted; 33,965 points over 53.249 d, white noise 23930 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.27331 d | 14390 | 1.17 | 5.851 | 3 | candidate |
| 16.37326 d | 9429 | 2.14 | 5.801 | 4 | candidate |
| 5.587342 d | 5354 | 2.27 | 5.457 | 10 | candidate |
| 6.389835 d | 11500 | 0.62 | 5.351 | 8 | candidate |
| 0.5980188 d | 2751 | 1.04 | 5.177 | 80 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1962 b subtracted; 64,594 points over 1459.45 d, white noise 304.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.526243 d | 75.21 | 3.02 | 9.247 | 303 | threshold |
| 3.33931 d | 69.18 | 2.52 | 8.953 | 404 | threshold |
| 9.052745 d | 105.5 | 2.54 | 8.397 | 154 | alias |
| 1.669652 d | 37.92 | 2.37 | 6.668 | 798 | alias (odd/even depths differ by 6.0σ; odd/even depths differ by 5.5σ (71 and 9 ppm): an eclipsing binary at 3.3393 d?) |
| 6.678653 d | 81.95 | 2.03 | 6.622 | 198 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

