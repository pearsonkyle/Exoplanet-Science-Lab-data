# Kepler-207

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159217436 | 10 | 30 min, 10 min, 2 min | 103,912 | 2458683 to 2460559 |
| Kepler | kplr006685609 | 21 | 29 min, 59 s | 361,190 | 2454954 to 2456424 |

## Kepler-207 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 159 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 763 | folded (SNR 30.7) | — | 0.00902 +0.00030 −0.00029 | 84.95 +2.83 −1.99 | 0.331 +0.114 −0.184 | 3.76 +0.13 −0.14 | 3.154 +0.100 −0.077 | 81 +5 −5 | ok, 252 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 818 transits folded at one period: T0 2455688.69968 ± 0.00241, P 1.6118979 ± 0.00000916 d, 82.8 ppm in the fold.

Kepler fit: 252 of 755 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-207 b folded, Kepler](figures/Kepler-207_b_kepler_fold.svg)

## Kepler-207 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 3.89) | — | — | — | — | — | — | — | not run |
| Kepler | 404 | folded (SNR 21.9) | — | 0.00825 +0.00034 −0.00029 | 87.88 +1.45 −1.87 | 0.212 +0.178 −0.144 | 5.69 +0.21 −0.19 | 4.051 +0.147 −0.173 | 68 +6 −5 | ok, 201 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 430 transits folded at one period: T0 2455688.11469 ± 0.00345, P 3.0715565 ± 0.000025 d, 72.5 ppm in the fold.

Kepler fit: 201 of 401 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-207 c folded, Kepler](figures/Kepler-207_c_kepler_fold.svg)

## Kepler-207 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 73.6) | — | 0.01976 +0.00029 −0.00032 | 85.80 +0.44 −0.41 | 0.641 +0.035 −0.045 | 8.74 +0.38 −0.32 | 4.082 +0.048 −0.042 | 391 +12 −13 | ok, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 227 transits folded at one period: T0 2455689.88818 ± 0.00327, P 5.8680698 ± 0.0000453 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-207 d folded, Kepler](figures/Kepler-207_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-207 b, Kepler-207 c, Kepler-207 d subtracted; 103,362 points over 1875.84 d, white noise 3493 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.6. Listed: 97.85379 d (96440 ppm, SNR 73.97, 3 transits); 55.91418 d (66000 ppm, SNR 64.55, 4 transits); 3.54518 d (4826 ppm, SNR 18.94, 53 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.34241 d | 195700 | 0.451 | 84.34 | 1 | threshold (1 transit with data) |
| 94.30744 d | 100800 | 0.451 | 80.38 | 2 | residue (one transit deviates (epoch 11, 46.7σ; another planet's transit or a gap's edge?)) |
| 97.85379 d | 96440 | 0.665 | 73.97 | 3 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 443.2; odd/even depths differ by 26.8σ) |
| 95.72367 d | 118900 | 0.451 | 67.89 | 1 | residue (1 transit with data) |
| 53.88993 d | 70380 | 0.451 | 67.34 | 3 | residue (one transit deviates (epoch 20, 57.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 63.1σ (201479 and 37829 ppm): an eclipsing binary at 107.7799 d?; odd/even transits offset by -5.0 min (38.2σ): an eccentric eclipsing binary at 107.7799 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-207 b, Kepler-207 c, Kepler-207 d subtracted; 360,350 points over 1470.42 d, white noise 121.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.20387 d | 51.76 | 15.6 | 7.699 | 34 | alias (inconsistent depths: χ²/dof 6.5) |
| 64.49097 d | 79.16 | 8.31 | 6.076 | 17 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 14, 8.8σ; another planet's transit or a gap's edge?)) |
| 3.071776 d | 24.72 | 2.42 | 5.946 | 401 | residue (inconsistent depths: χ²/dof 1.7) |
| 86.02481 d | 85.85 | 6.86 | 5.593 | 14 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 10, 8.6σ; another planet's transit or a gap's edge?)) |
| 54.98623 d | 50.37 | 11.8 | 5.471 | 22 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 5.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

