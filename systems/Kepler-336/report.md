# Kepler-336

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122298677 | 9 | 30 min, 10 min, 2 min | 88,187 | 2458683 to 2460559 |
| Kepler | kplr006037581 | 19 | 29 min, 59 s | 164,210 | 2454954 to 2456424 |

## Kepler-336 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 631 | folded (SNR 12.3) | — | 0.00734 +0.00038 −0.00033 | 85.73 +2.72 −3.23 | 0.394 +0.217 −0.246 | 5.21 +0.50 −0.60 | 2.724 +0.170 −0.137 | 54 +6 −5 | ok, 603 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 667 transits folded at one period: T0 2455688.21485 ± 0.00238, P 2.0248302 ± 0.0000116 d, 50.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-336 b folded, Kepler](figures/Kepler-336_b_kepler_fold.svg)

## Kepler-336 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.85) | — | — | — | — | — | — | — | not run |
| Kepler | 133 | folded (SNR 22.4) | — | 0.01523 +0.00067 −0.00052 | 88.30 +1.09 −1.09 | 0.458 +0.189 −0.278 | 15.35 +1.57 −2.10 | 4.326 +0.120 −0.092 | 232 +21 −15 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455689.57710 ± 0.00359, P 9.5999086 ± 0.0000811 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-336 c folded, Kepler](figures/Kepler-336_c_kepler_fold.svg)

## Kepler-336 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | folded (SNR 19.7) | — | 0.01630 +0.00107 −0.00100 | 88.52 +0.76 −0.59 | 0.673 +0.115 −0.276 | 26.17 +5.57 −4.55 | 4.635 +0.192 −0.191 | 266 +36 −32 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455687.77727 ± 0.00345, P 20.6789979 ± 0.000168 d, 270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-336 d folded, Kepler](figures/Kepler-336_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-336 b, Kepler-336 c, Kepler-336 d subtracted; 87,714 points over 1875.84 d, white noise 6287 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.93952 d | 499800 | 0.394 | 120.8 | 1 | threshold (1 transit with data) |
| 78.95303 d | 498500 | 0.394 | 120.5 | 1 | alias (1 transit with data) |
| 72.07038 d | 337400 | 0.394 | 99.26 | 1 | alias (1 transit with data) |
| 90.0883 d | 334600 | 0.394 | 98.79 | 1 | threshold (1 transit with data) |
| 60.05887 d | 334600 | 0.394 | 98.79 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-336 b, Kepler-336 c, Kepler-336 d subtracted; 163,604 points over 1470.42 d, white noise 143.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.93443 d | 133.3 | 11.9 | 8.433 | 21 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 9.9; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (235 and 41 ppm): an eclipsing binary at 129.8689 d?) |
| 67.15688 d | 138.8 | 11.7 | 8.426 | 20 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 9.2) |
| 69.92961 d | 142.5 | 11.2 | 8.337 | 20 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 9.9) |
| 30.37367 d | 86.53 | 10.4 | 7.313 | 42 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 5.1) |
| 17.75798 d | 87.98 | 3.85 | 6.702 | 69 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 3.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

