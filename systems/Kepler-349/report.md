# Kepler-349

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270615037 | 2 | 2 min | 36,434 | 2460507 to 2460559 |
| Kepler | kplr008564674 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-349 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 226 | folded (SNR 23.6) | — | 0.01889 +0.00057 −0.00065 | 87.26 +0.30 −0.31 | 0.673 +0.046 −0.052 | 14.03 +0.61 −0.61 | 2.460 +0.113 −0.073 | 357 +22 −24 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455691.92292 ± 0.00194, P 5.9297443 ± 0.0000273 d, 318 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-349 b folded, Kepler](figures/Kepler-349_b_kepler_fold.svg)

## Kepler-349 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.72) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 19.5) | — | 0.01897 +0.00059 −0.00054 | 88.52 +0.21 −0.19 | 0.590 +0.051 −0.064 | 22.78 +1.08 −0.95 | 3.413 +0.083 −0.080 | 360 +23 −20 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455693.83359 ± 0.00262, P 12.2476033 ± 0.0000762 d, 345 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-349 c folded, Kepler](figures/Kepler-349_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-349 b, Kepler-349 c subtracted; 36,273 points over 52.6539 d, white noise 19190 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.3502 d | 14430 | 0.859 | 5.865 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 18.26457 d | 10290 | 1.7 | 5.86 | 3 | alias |
| 5.543579 d | 11710 | 0.462 | 5.703 | 8 | residue |
| 0.7707011 d | 4624 | 0.348 | 5.694 | 68 | candidate |
| 4.727552 d | 10660 | 0.358 | 5.355 | 11 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-349 b, Kepler-349 c subtracted; 64,496 points over 1459.45 d, white noise 266.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.73467 d | 613.6 | 7.96 | 16.74 | 15 | residue (inconsistent depths: χ²/dof 14.5; secondary eclipse at phase 0.853, 83% of the transit's depth (SNR 15.2): a companion that bright is a star (eclipsing binary)) |
| 74.11678 d | 354.2 | 9.64 | 11.68 | 17 | residue (inconsistent depths: χ²/dof 12.8; odd/even depths differ by 9.6σ; odd/even depths differ by 9.6σ (638 and 60 ppm): an eclipsing binary at 148.2336 d?; secondary eclipse at phase 0.680, 69% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 42.86933 d | 249.6 | 9.48 | 11.44 | 33 | residue (inconsistent depths: χ²/dof 6.5; odd/even depths differ by 9.8σ; odd/even depths differ by 9.4σ (466 and 59 ppm): an eclipsing binary at 85.7387 d?; secondary eclipse at phase 0.296, 91% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 28.57452 d | 210.8 | 7.62 | 10.66 | 49 | residue (inconsistent depths: χ²/dof 6.0; secondary eclipse at phase 0.443, 76% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 7.883852 d | 78.91 | 15.3 | 10.51 | 175 | residue (inconsistent depths: χ²/dof 3.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

