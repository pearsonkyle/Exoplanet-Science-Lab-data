# Kepler-260

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137348863 | 1 | 2 min | 17,051 | 2460313 to 2460340 |
| Kepler | kplr002854698 | 18 | 29 min, 59 s | 211,533 | 2454965 to 2456424 |

## Kepler-260 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.8) | — | — | — | — | — | — | — | not run |
| Kepler | 147 | folded (SNR 39.5) | — | 0.01991 +0.00043 −0.00045 | 88.68 +0.33 −0.28 | 0.434 +0.070 −0.097 | 18.81 +0.74 −0.75 | 3.076 +0.051 −0.053 | 396 +17 −18 | ok, 146 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455691.54834 ± 0.00263, P 8.1873722 ± 0.0000511 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-260 b folded, Kepler](figures/Kepler-260_b_kepler_fold.svg)

## Kepler-260 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | folded (SNR 9.94) | — | 0.01364 +0.00067 −0.00072 | 89.73 +0.12 −0.08 | 0.395 +0.100 −0.172 | 83.21 +3.11 −2.93 | 6.501 +0.284 −0.222 | 186 +19 −19 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455679.16838 ± 0.00698, P 76.0505263 ± 0.00126 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-260 c folded, Kepler](figures/Kepler-260_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-260 b, Kepler-260 c subtracted; 16,952 points over 26.665 d, white noise 12430 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 2.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9424345 d | 4457 | 2.62 | 9.079 | 22 | alias (secondary eclipse at phase 0.521, 82% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 1.412554 d | 4971 | 2.29 | 7.809 | 16 | threshold |
| 2.355714 d | 6126 | 1.94 | 6.846 | 9 | candidate |
| 1.883227 d | 4768 | 2.51 | 6.726 | 11 | alias |
| 1.177269 d | 4121 | 1.54 | 6.233 | 19 | alias (odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (6807 and 1819 ppm): an eclipsing binary at 2.3545 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-260 b, Kepler-260 c subtracted; 210,752 points over 1459.46 d, white noise 249.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.31522 d | 225.6 | 6.01 | 12.97 | 20 | residue (inconsistent depths: χ²/dof 7.9) |
| 91.45252 d | 222.4 | 7.63 | 10.86 | 11 | residue (inconsistent depths: χ²/dof 29.4; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (169 and 322 ppm): an eclipsing binary at 182.9050 d?) |
| 86.13082 d | 285.2 | 4.59 | 10.73 | 13 | threshold (inconsistent depths: χ²/dof 15.7; odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (118 and 422 ppm): an eclipsing binary at 172.2616 d?) |
| 38.48854 d | 161.1 | 5.24 | 10.48 | 32 | alias (inconsistent depths: χ²/dof 12.3) |
| 52.93946 d | 217.9 | 3.9 | 10.13 | 23 | threshold (inconsistent depths: χ²/dof 15.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (141 and 287 ppm): an eclipsing binary at 105.8789 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
