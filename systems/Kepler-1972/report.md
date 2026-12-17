# Kepler-1972

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121604440 | 9 | 30 min, 2 min | 146,818 | 2458683 to 2460533 |
| Kepler | kplr004735826 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1972 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 10.6) | — | 0.00412 +0.00018 −0.00019 | 89.39 +0.41 −0.64 | 0.125 +0.127 −0.084 | 11.68 +0.38 −0.37 | 4.895 +0.183 −0.194 | 17 +2 −2 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455691.98242 ± 0.00541, P 7.5475317 ± 0.0000963 d, 16.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1972 b folded, Kepler](figures/Kepler-1972_b_kepler_fold.svg)

## Kepler-1972 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 7.18) | — | 0.00372 +0.00028 −0.00028 | 89.32 +0.49 −0.71 | 0.184 +0.184 −0.133 | 15.58 +0.48 −0.51 | 5.437 +0.210 −0.273 | 14 +2 −2 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455688.97425 ± 0.0085, P 11.3226567 ± 0.000227 d, 13.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1972 c folded, Kepler](figures/Kepler-1972_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1972 b, Kepler-1972 c subtracted; 146,225 points over 1849.75 d, white noise 1550 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5393362 d | 55.02 | 2.96 | 5.551 | 431 | alias |
| 5.951054 d | 264.9 | 1.19 | 5.393 | 37 | candidate |
| 1.349017 d | 104.3 | 1.8 | 5.266 | 172 | candidate |
| 5.401426 d | 256.5 | 1.06 | 5.237 | 41 | candidate |
| 5.121908 d | 265.6 | 0.966 | 5.19 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1972 b, Kepler-1972 c subtracted; 65,047 points over 1470.42 d, white noise 50.08 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.020222 d | 14.36 | 3.59 | 9.598 | 331 | threshold |
| 8.040396 d | 17.36 | 3.81 | 8.535 | 170 | alias |
| 1.3401 d | 5.868 | 3.6 | 6.834 | 1004 | alias (inconsistent depths: χ²/dof 1.3) |
| 2.010053 d | 6.59 | 4.29 | 6.808 | 672 | alias (inconsistent depths: χ²/dof 1.2; odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (12 and 2 ppm): an eclipsing binary at 4.0201 d?) |
| 6.004285 d | 11.13 | 4.11 | 6.543 | 227 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

