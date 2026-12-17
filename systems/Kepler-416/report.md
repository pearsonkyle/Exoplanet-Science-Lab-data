# Kepler-416

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137217372 | 3 | 2 min | 55,301 | 2460340 to 2460559 |
| Kepler | kplr004157325 | 24 | 29 min, 59 s | 670,539 | 2455185 to 2456424 |

## Kepler-416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 46.9) | — | 0.02114 +0.00044 −0.00038 | 89.25 +0.51 −0.60 | 0.191 +0.142 −0.130 | 14.63 +0.36 −0.55 | 3.299 +0.053 −0.049 | 447 +19 −16 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 179 transits folded at one period: T0 2455805.71403 ± 0.00278, P 6.3194435 ± 0.0000491 d, 477 ppm in the fold.

Kepler fit: 84 of 167 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-416 b folded, Kepler](figures/Kepler-416_b_kepler_fold.svg)

## Kepler-416 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 34) | — | 0.02076 +0.00040 −0.00043 | 89.61 +0.26 −0.37 | 0.155 +0.140 −0.103 | 22.52 +0.47 −0.73 | 4.156 +0.082 −0.056 | 431 +17 −17 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455803.79652 ± 0.00368, P 12.2094576 ± 0.000126 d, 430 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-416 c folded, Kepler](figures/Kepler-416_c_kepler_fold.svg)

## Kepler-416 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 345 | folded (SNR 25.3) | — | 0.01316 +0.00049 −0.00055 | 88.87 +0.80 −0.96 | 0.176 +0.144 −0.124 | 8.90 +0.30 −0.33 | 2.618 +0.079 −0.078 | 173 +13 −14 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 363 transits folded at one period: T0 2455805.13113 ± 0.00223, P 3.0764393 ± 0.0000191 d, 192 ppm in the fold.

Kepler fit: 113 of 338 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-416 d folded, Kepler](figures/Kepler-416_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-416 b, Kepler-416 c, Kepler-416 d subtracted; 55,052 points over 219.427 d, white noise 27800 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 3.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.812968 d | 4236 | 5.93 | 5.852 | 28 | candidate |
| 8.437539 d | 7603 | 5.76 | 5.83 | 9 | candidate |
| 6.213293 d | 6893 | 4.68 | 5.469 | 13 | residue |
| 20.28268 d | 22010 | 1.45 | 5.325 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 11.26236 d | 9377 | 3 | 4.772 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-416 b, Kepler-416 c, Kepler-416 d subtracted; 668,515 points over 1238.55 d, white noise 662.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.84301 d | 177.5 | 3.8 | 9.848 | 42 | threshold |
| 97.2961 d | 320 | 3.26 | 8.632 | 11 | threshold (inconsistent depths: χ²/dof 18.0) |
| 50.80379 d | 107.9 | 8.77 | 7.337 | 22 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 7.9; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (45 and 167 ppm): an eclipsing binary at 101.6076 d?) |
| 33.86926 d | 86.73 | 9.16 | 7.08 | 31 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 6.7) |
| 12.42084 d | 79.96 | 4.12 | 6.496 | 84 | residue (inconsistent depths: χ²/dof 1.8; odd/even depths differ by 6.6σ; odd/even depths differ by 6.1σ (161 and 9 ppm): an eclipsing binary at 24.8417 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

