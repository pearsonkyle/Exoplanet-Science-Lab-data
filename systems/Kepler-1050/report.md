# Kepler-1050

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48216453 | 11 | 30 min, 10 min, 2 min | 84,570 | 2458683 to 2460559 |
| Kepler | kplr011069176 | 24 | 29 min, 59 s | 539,585 | 2454954 to 2456391 |

## Kepler-1050 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 16.3) | — | 0.01130 +0.00054 −0.00049 | 88.96 +0.69 −0.73 | 0.448 +0.201 −0.282 | 24.62 +2.46 −3.66 | 4.329 +0.123 −0.124 | 128 +12 −11 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455668.45610 ± 0.00389, P 15.3788236 ± 0.000144 d, 116 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1050 b folded, Kepler](figures/Kepler-1050_b_kepler_fold.svg)

## Kepler-1050 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 14.8) | — | 0.01247 +0.00087 −0.00068 | 88.77 +0.68 −0.54 | 0.675 +0.125 −0.302 | 31.44 +7.25 −5.53 | 3.862 +0.187 −0.183 | 155 +23 −17 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455679.52330 ± 0.0032, P 21.1288962 ± 0.000163 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1050 c folded, Kepler](figures/Kepler-1050_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1050 b, Kepler-1050 c subtracted; 84,085 points over 1875.84 d, white noise 3264 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.0597 d | 390600 | 0.343 | 117.1 | 1 | residue (1 transit with data) |
| 89.03182 d | 386500 | 0.343 | 116.4 | 1 | residue (1 transit with data) |
| 59.35454 d | 386500 | 0.343 | 116.4 | 1 | residue (1 transit with data) |
| 71.28802 d | 344000 | 0.343 | 109.8 | 0 | residue (0 transits with data) |
| 98.47214 d | 154400 | 0.343 | 73.7 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1050 b, Kepler-1050 c subtracted; 537,766 points over 1437.39 d, white noise 129.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.88505 d | 131.1 | 8.48 | 11.3 | 18 | threshold (inconsistent depths: χ²/dof 25.8; odd/even depths differ by 7.0σ; odd/even depths differ by 7.2σ (45 and 210 ppm): an eclipsing binary at 153.7701 d?) |
| 84.37476 d | 123.4 | 8.74 | 9.866 | 14 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (190 and 80 ppm): an eclipsing binary at 168.7495 d?) |
| 69.27651 d | 100.4 | 11.9 | 9.722 | 16 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 24.7; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (128 and 65 ppm): an eclipsing binary at 138.5530 d?) |
| 88.43661 d | 88.67 | 16.1 | 9.617 | 14 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 14.3; odd/even depths differ by 3.9σ; odd/even depths differ by 4.2σ (52 and 129 ppm): an eclipsing binary at 176.8732 d?) |
| 50.01174 d | 85.41 | 8.67 | 8.973 | 25 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 13.9; odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (161 and 30 ppm): an eclipsing binary at 100.0235 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

