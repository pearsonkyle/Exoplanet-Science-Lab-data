# Kepler-1603

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271537714 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007046035 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1603 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 593 | folded (SNR 9.53) | — | 0.00848 +0.00042 −0.00039 | 83.51 +3.63 −2.96 | 0.437 +0.152 −0.235 | 3.87 +0.28 −0.30 | 4.128 +0.150 −0.166 | 72 +7 −7 | ok, 585 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 634 transits folded at one period: T0 2455694.02587 ± 0.00441, P 2.2716353 ± 0.0000238 d, 61.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1603 b folded, Kepler](figures/Kepler-1603_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1603 b subtracted; 36,397 points over 52.6539 d, white noise 43060 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.631627 d | 15480 | 0.556 | 4.876 | 14 | candidate |
| 1.15194 d | 12130 | 0.266 | 4.739 | 45 | candidate |
| 2.14191 d | 9533 | 0.784 | 4.645 | 24 | unstable |
| 1.702548 d | 7940 | 0.859 | 4.619 | 31 | residue |
| 1.275375 d | 9020 | 0.523 | 4.584 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1603 b subtracted; 64,586 points over 1459.45 d, white noise 393.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.5749 d | 165 | 2.25 | 6.337 | 66 | alias |
| 7.191585 d | 94.5 | 2.15 | 6.079 | 190 | alias |
| 2.838182 d | 80.88 | 0.86 | 5.234 | 0 |  (0 transits with data) |
| 1.560147 d | 62.76 | 0.705 | 4.925 | 0 |  (0 transits with data) |
| 1.265818 d | 42.71 | 1.12 | 4.703 | 298 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

