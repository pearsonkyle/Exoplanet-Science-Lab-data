# Kepler-1688

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122068161 | 9 | 30 min, 10 min, 2 min | 86,766 | 2458683 to 2460559 |
| Kepler | kplr005953297 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1688 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 239 | folded (SNR 22.1) | — | 0.01224 +0.00039 −0.00045 | 88.27 +0.44 −0.38 | 0.510 +0.081 −0.112 | 16.86 +0.86 −0.93 | 2.228 +0.065 −0.059 | 150 +10 −11 | ok, 231 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455696.55914 ± 0.00191, P 5.6200704 ± 0.0000255 d, 149 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1688 b folded, Kepler](figures/Kepler-1688_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1688 b subtracted; 86,262 points over 1875.84 d, white noise 6124 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6087413 d | 554.5 | 3.15 | 8.283 | 378 | threshold |
| 0.9118593 d | 796.6 | 1.97 | 7.03 | 243 | candidate |
| 1.520602 d | 689.2 | 3.54 | 7.006 | 153 | alias |
| 1.21652 d | 814.6 | 2.25 | 6.829 | 189 | alias |
| 2.13065 d | 780.9 | 3.39 | 6.472 | 106 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1688 b subtracted; 64,545 points over 1459.45 d, white noise 181.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.55626 d | 277.6 | 3.14 | 10.85 | 12 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 33.0; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (429 and 129 ppm): an eclipsing binary at 199.1125 d?) |
| 61.8246 d | 140.5 | 5.82 | 10.72 | 21 | residue (inconsistent depths: χ²/dof 4.5; secondary eclipse at phase 0.459, 89% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 86.82463 d | 167.8 | 4.65 | 9.858 | 17 | threshold (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 21.4; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (280 and 51 ppm): an eclipsing binary at 173.6493 d?) |
| 82.35277 d | 166.2 | 4.57 | 9.759 | 17 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 20.8; odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (73 and 269 ppm): an eclipsing binary at 164.7055 d?) |
| 52.2985 d | 180.6 | 2.84 | 9.658 | 24 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 13.8; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (79 and 297 ppm): an eclipsing binary at 104.5970 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

