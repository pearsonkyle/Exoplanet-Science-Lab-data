# Kepler-352

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269271535 | 8 | 30 min, 10 min, 2 min | 80,759 | 2458683 to 2460559 |
| Kepler | kplr009489524 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-352 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 140 | folded (SNR 14.8) | — | 0.01034 +0.00037 −0.00035 | 89.43 +0.36 −0.31 | 0.253 +0.127 −0.158 | 25.05 +0.75 −0.78 | 2.982 +0.086 −0.082 | 107 +8 −7 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 145 transits folded at one period: T0 2455689.98966 ± 0.00238, P 10.0552807 ± 0.0000564 d, 101 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-352 b folded, Kepler](figures/Kepler-352_b_kepler_fold.svg)

## Kepler-352 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 22.5) | — | 0.01661 +0.00103 −0.00095 | 88.64 +0.09 −0.09 | 0.825 +0.038 −0.045 | 34.58 +1.29 −1.09 | 2.146 +0.185 −0.201 | 276 +35 −31 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455688.54345 ± 0.00158, P 16.3327591 ± 0.0000608 d, 253 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-352 c folded, Kepler](figures/Kepler-352_c_kepler_fold.svg)

## Kepler-352 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | folded (SNR 9.78) | — | 0.00696 +0.00056 −0.00060 | 88.29 +0.47 −0.30 | 0.579 +0.093 −0.151 | 19.45 +0.64 −0.60 | 2.236 +0.209 −0.203 | 48 +8 −8 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 211 transits folded at one period: T0 2455688.23845 ± 0.00244, P 6.8872391 ± 0.0000396 d, 59 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-352 d folded, Kepler](figures/Kepler-352_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-352 b, Kepler-352 c, Kepler-352 d subtracted; 80,361 points over 1875.84 d, white noise 3065 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7107714 d | 628.7 | 2.09 | 10.37 | 284 | threshold (secondary eclipse at phase 0.510, 91% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.5330816 d | 550.9 | 1.91 | 9.995 | 377 | threshold (secondary eclipse at phase 0.673, 86% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 0.8875988 d | 850.7 | 1.16 | 9.777 | 188 | threshold |
| 1.066149 d | 760.8 | 1.7 | 9.268 | 187 | threshold (secondary eclipse at phase 0.322, 86% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 1.422946 d | 755.5 | 1.7 | 8.008 | 142 | alias (secondary eclipse at phase 0.755, 90% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-352 b, Kepler-352 c, Kepler-352 d subtracted; 64,985 points over 1470.42 d, white noise 126.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Listed: 48.19471 d (216.7 ppm, SNR 19.85, 27 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.42141 d | 276.8 | 6.6 | 20.21 | 18 | residue (inconsistent depths: χ²/dof 59.4; odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (346 and 215 ppm): an eclipsing binary at 160.8428 d?; secondary eclipse at phase 0.625, 87% of the transit's depth (SNR 17.1): a companion that bright is a star (eclipsing binary)) |
| 48.19471 d | 216.7 | 7.13 | 19.85 | 27 | threshold (inconsistent depths: χ²/dof 41.9; odd/even transits offset by -79.2 min (4.0σ): an eccentric eclipsing binary at 96.3894 d?; secondary eclipse at phase 0.564, 62% of the transit's depth (SNR 13.1): a companion that bright is a star (eclipsing binary)) |
| 96.4509 d | 246.4 | 7.62 | 17.63 | 15 | residue (inconsistent depths: χ²/dof 27.6; odd/even transits offset by 92.6 min (4.2σ): an eccentric eclipsing binary at 192.9018 d?; secondary eclipse at phase 0.143, 74% of the transit's depth (SNR 12.2): a companion that bright is a star (eclipsing binary)) |
| 16.33183 d | 104.9 | 5.91 | 15.59 | 84 | residue (inconsistent depths: χ²/dof 14.6; secondary eclipse at phase 0.435, 52% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 41.65453 d | 157.6 | 5.76 | 14.93 | 35 | residue (inconsistent depths: χ²/dof 22.9; odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (120 and 199 ppm): an eclipsing binary at 83.3091 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

