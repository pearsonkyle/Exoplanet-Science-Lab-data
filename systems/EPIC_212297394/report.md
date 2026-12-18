# EPIC 212297394

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287331845 | 2 | 2 min | 26,933 | 2459308 to 2460799 |
| K2 | ktwo212297394 | 1 | 29 min | 3,275 | 2457218 to 2457296 |

## EPIC 212297394 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| K2 | 32 | not recovered (fold SNR 5.3) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.3; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 212297394 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| K2 | 15 | folded (SNR 8.64) | — | 0.02341 +0.00176 −0.00166 | 88.92 +0.76 −0.69 | 0.288 +0.179 −0.200 | 15.30 +0.52 −0.59 | 2.541 +0.126 −0.165 | 548 +85 −75 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 15 transits folded at one period: T0 2457258.94807 ± 0.00308, P 5.2116218 ± 0.00071 d, 711 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 23270 m/s, mass < 198.6 M Jup (95%), e held.

![EPIC 212297394 c folded, K2](figures/EPIC_212297394_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 212297394 b, EPIC 212297394 c subtracted; 26,814 points over 1490.48 d, white noise 9587 ppm; periods 0.5 to 28.188 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.515153 d | 4126 | 0.852 | 6.105 | 12 | candidate |
| 2.972097 d | 4266 | 0.656 | 5.992 | 13 | candidate |
| 1.198985 d | 1899 | 1.19 | 5.5 | 31 | candidate |
| 0.984507 d | 2907 | 0.419 | 5.486 | 37 | candidate |
| 0.7077189 d | 2350 | 0.409 | 5.331 | 55 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 212297394 b, EPIC 212297394 c subtracted; 3,162 points over 78.2949 d, white noise 314.2 ppm; periods 0.5 to 39.147 d; the periodogram's noise floor is SNR 4.78. Listed: 20.39435 d (3446 ppm, SNR 16.78, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.39435 d | 3446 | 2.44 | 16.78 | 2 | threshold (single event: one transit carries 50% of the SNR²; odd/even depths differ by 10.3σ (116 and 3475 ppm): an eclipsing binary at 40.7887 d?) |
| 14.68454 d | 3329 | 0.807 | 14.74 | 0 | threshold (0 transits with data) |
| 20.05109 d | 2084 | 2.5 | 14.47 | 3 | residue (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 1, -8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 10.7σ (141 and 3397 ppm): an eclipsing binary at 40.1022 d?) |
| 22.90824 d | 3374 | 3.07 | 13.66 | 1 |  (1 transit with data) |
| 27.74751 d | 2778 | 2.58 | 13.54 | 2 | alias (single event: one transit carries 74% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

