# Kepler-903

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121732589 | 4 | 2 min | 70,677 | 2460313 to 2460533 |
| Kepler | kplr005438757 | 18 | 29 min, 59 s | 163,738 | 2454965 to 2456424 |

## Kepler-903 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 22.3) | — | 0.01302 +0.00038 −0.00037 | 88.67 +0.82 −0.68 | 0.296 +0.135 −0.181 | 12.71 +0.46 −0.58 | 6.034 +0.131 −0.183 | 169 +10 −10 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 133 transits folded at one period: T0 2455691.26876 ± 0.00504, P 10.3507474 ± 0.000124 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-903 b folded, Kepler](figures/Kepler-903_b_kepler_fold.svg)

## Kepler-903 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 11) | — | 0.01342 +0.00063 −0.00060 | 89.25 +0.16 −0.13 | 0.553 +0.066 −0.096 | 42.11 +2.39 −2.14 | 9.662 +0.313 −0.235 | 180 +17 −16 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455676.82631 ± 0.00941, P 62.9227999 ± 0.00141 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-903 c folded, Kepler](figures/Kepler-903_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-903 b, Kepler-903 c subtracted; 70,272 points over 220.275 d, white noise 18430 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.55255 d | 7894 | 1.83 | 5.641 | 4 | candidate |
| 1.64366 d | 3283 | 0.593 | 5.103 | 62 | candidate |
| 2.127878 d | 4408 | 0.448 | 5.079 | 45 | candidate |
| 7.300749 d | 6756 | 0.556 | 5.02 | 15 | candidate |
| 0.9514422 d | 2320 | 0.637 | 4.801 | 102 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-903 b, Kepler-903 c subtracted; 163,147 points over 1459.45 d, white noise 253.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.545348 d | 62.54 | 0.716 | 5.821 | 27 | alias |
| 3.125005 d | 79.47 | 0.543 | 5.804 | 22 | candidate |
| 1.549021 d | 61.94 | 0.426 | 5.72 | 50 | alias |
| 11.14666 d | 106 | 0.99 | 5.58 | 9 | unstable |
| 1.849927 d | 46.71 | 0.791 | 5.396 | 39 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

