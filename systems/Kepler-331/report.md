# Kepler-331

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004263293 | 25 | 29 min, 59 s | 641,616 | 2454965 to 2456391 |

## Kepler-331 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 148 | folded (SNR 33.7) | — | 0.03301 +0.00083 −0.00079 | 88.83 +0.19 −0.21 | 0.499 +0.065 −0.071 | 24.45 +0.92 −1.05 | 2.391 +0.040 −0.038 | 1090 +56 −52 | ok, 113 windows |

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455677.29921 ± 0.00205, P 8.4574824 ± 0.0000421 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-331 b folded, Kepler](figures/Kepler-331_b_kepler_fold.svg)

## Kepler-331 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 74 | folded (SNR 25.7) | — | 0.03492 +0.00080 −0.00081 | 89.09 +0.10 −0.09 | 0.624 +0.036 −0.052 | 39.27 +1.61 −1.40 | 2.775 +0.055 −0.047 | 1220 +57 −56 | ok, 72 windows |

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455677.53486 ± 0.00235, P 17.2811259 ± 0.0000985 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-331 c folded, Kepler](figures/Kepler-331_c_kepler_fold.svg)

## Kepler-331 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 40 | folded (SNR 15.7) | — | 0.03346 +0.00125 −0.00131 | 89.22 +0.05 −0.05 | 0.805 +0.025 −0.028 | 58.94 +2.25 −2.07 | 2.693 +0.110 −0.089 | 1119 +86 −86 | ok, 40 windows |

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455682.22167 ± 0.0022, P 32.1339201 ± 0.000172 d, 862 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-331 d folded, Kepler](figures/Kepler-331_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-331 b, Kepler-331 c, Kepler-331 d subtracted; 640,013 points over 1426.42 d, white noise 844 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.28111 d | 421.3 | 4.83 | 14.86 | 73 | residue (inconsistent depths: χ²/dof 7.0) |
| 34.56233 d | 553.3 | 3.35 | 11.34 | 37 | residue (inconsistent depths: χ²/dof 5.6; secondary eclipse at phase 0.499, 69% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 51.85409 d | 523.9 | 4.53 | 10.05 | 24 | residue (inconsistent depths: χ²/dof 7.7; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (686 and 356 ppm): an eclipsing binary at 103.7082 d?) |
| 5.760405 d | 162.3 | 4.68 | 9.489 | 212 | residue (inconsistent depths: χ²/dof 4.1) |
| 86.42114 d | 509.9 | 6.6 | 9.361 | 14 | alias (inconsistent depths: χ²/dof 8.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

