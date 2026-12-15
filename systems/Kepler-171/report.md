# Kepler-171

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239229224 | 4 | 2 min | 74,179 | 2460313 to 2460559 |
| Kepler | kplr006381846 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Kepler-171 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 308 | folded (SNR 64.7) | — | 0.02488 +0.00046 −0.00043 | 89.13 +0.58 −0.66 | 0.170 +0.123 −0.113 | 11.30 +0.24 −0.31 | 2.837 +0.049 −0.037 | 619 +23 −21 | ok, 149 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 331 transits folded at one period: T0 2455694.43023 ± 0.00244, P 4.1669731 ± 0.0000241 d, 665 ppm in the fold.

Kepler fit: 149 of 297 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-171 b folded, Kepler](figures/Kepler-171_b_kepler_fold.svg)

## Kepler-171 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 112 | folded (SNR 47.1) | — | 0.03104 +0.00069 −0.00060 | 88.11 +0.17 −0.15 | 0.741 +0.029 −0.034 | 22.40 +1.16 −0.89 | 2.800 +0.046 −0.048 | 964 +44 −37 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455692.58373 ± 0.00228, P 11.4634602 ± 0.000062 d, 829 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-171 c folded, Kepler](figures/Kepler-171_c_kepler_fold.svg)

## Kepler-171 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 10.2) | — | 0.01605 +0.00121 −0.00146 | 89.29 +0.31 −0.12 | 0.645 +0.081 −0.281 | 51.74 +2.53 −2.25 | 4.539 +0.965 −0.334 | 258 +40 −45 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455713.95360 ± 0.00463, P 39.6065703 ± 0.000435 d, 248 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-171 d folded, Kepler](figures/Kepler-171_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-171 b, Kepler-171 c, Kepler-171 d subtracted; 73,854 points over 246.344 d, white noise 29990 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.401303 d | 9639 | 0.212 | 5.94 | 73 | alias |
| 3.860462 d | 4633 | 2.62 | 5.855 | 25 | unstable |
| 0.6913981 d | 6525 | 0.159 | 4.913 | 147 | alias |
| 3.011552 d | 3413 | 2.43 | 4.863 | 35 | candidate |
| 1.790606 d | 5061 | 0.604 | 4.739 | 60 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-171 b, Kepler-171 c, Kepler-171 d subtracted; 455,774 points over 1459.41 d, white noise 344.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.61868 d | 226.7 | 4.83 | 9.644 | 30 | residue (inconsistent depths: χ²/dof 6.3) |
| 79.23608 d | 322.2 | 4.05 | 9.15 | 17 | residue (inconsistent depths: χ²/dof 4.1) |
| 19.80985 d | 135.5 | 3.53 | 6.764 | 61 | residue (inconsistent depths: χ²/dof 3.8; odd/even depths differ by 5.7σ; odd/even depths differ by 5.8σ (256 and 21 ppm): an eclipsing binary at 39.6197 d?) |
| 63.85178 d | 356.5 | 1.53 | 6.736 | 20 | candidate |
| 2.974942 d | 142.7 | 0.389 | 6.353 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

