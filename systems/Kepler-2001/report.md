# Kepler-2001

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26488618 | 5 | 2 min | 81,421 | 2460368 to 2460584 |
| Kepler | kplr012061969 | 22 | 29 min, 59 s | 437,097 | 2454965 to 2456424 |

## Kepler-2001 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 1158 | folded (SNR 11.3) | — | 0.01527 +0.00142 −0.00141 | 86.74 +2.27 −2.56 | 0.322 +0.252 −0.225 | 5.68 +0.28 −0.28 | 1.401 +0.114 −0.167 | 233 +45 −41 | ok, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1237 transits folded at one period: T0 2455693.79704 ± 0.0013, P 1.0900015 ± 0.00000337 d, 147 ppm in the fold.

Kepler fit: 123 of 245 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-2001 b folded, Kepler](figures/Kepler-2001_b_kepler_fold.svg)

## Kepler-2001 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 12.6) | — | 0.01928 +0.00072 −0.00072 | 89.75 +0.17 −0.28 | 0.132 +0.149 −0.091 | 30.05 +1.40 −1.17 | 3.590 +0.159 −0.183 | 372 +28 −27 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455692.86550 ± 0.00286, P 14.0921614 ± 0.0000957 d, 394 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-2001 c folded, Kepler](figures/Kepler-2001_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-2001 b, Kepler-2001 c subtracted; 80,982 points over 216.64 d, white noise 43980 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.42283 d | 26370 | 5.95 | 7.344 | 2 | candidate (single event: one transit carries 91% of the SNR²) |
| 73.50639 d | 22850 | 7.26 | 7.101 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 5.50467 d | 5938 | 3.33 | 5.763 | 19 | candidate |
| 7.703083 d | 13950 | 0.688 | 5.522 | 16 | candidate |
| 0.6724859 d | 4780 | 0.511 | 5.411 | 169 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-2001 b, Kepler-2001 c subtracted; 436,067 points over 1459.45 d, white noise 684.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.09719 d | 385.3 | 5.14 | 15.37 | 88 | residue (inconsistent depths: χ²/dof 3.6) |
| 42.28296 d | 531.8 | 4.72 | 11.6 | 28 | residue (inconsistent depths: χ²/dof 7.8; secondary eclipse at phase 0.334, 64% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 28.18924 d | 471.9 | 3.74 | 11.49 | 45 | residue (inconsistent depths: χ²/dof 5.7; secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 70.48575 d | 567.6 | 5.66 | 10.69 | 18 | alias (inconsistent depths: χ²/dof 4.0) |
| 7.048668 d | 179.3 | 5.1 | 10.2 | 180 | residue (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 11.5σ; odd/even depths differ by 11.0σ (387 and -0 ppm): an eclipsing binary at 14.0973 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

