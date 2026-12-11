# Kepler-1019

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164556761 | 12 | 30 min, 2 min, 3 min | 166,743 | 2458683 to 2460559 |
| Kepler | kplr010190777 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1019 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 203 | not recovered (fold SNR 4.87) | — | — | — | — | — | — | — | not run |
| Kepler | 948 | folded (SNR 92.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1026 transits folded at one period: T0 2455688.19153 ± 0.00121, P 1.4112295 ± 0.00000401 d, 318 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1019 b subtracted; 165,996 points over 1875.84 d, white noise 5198 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.01141 d | 1774 | 2.95 | 9.844 | 18 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 81.0; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (2531 and 1272 ppm): an eclipsing binary at 32.0228 d?) |
| 29.31504 d | 3311 | 1.97 | 9.624 | 8 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 55, 25.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (4014 and 1666 ppm): an eclipsing binary at 58.6301 d?) |
| 1.00208 d | 374.1 | 3.17 | 8.97 | 292 | candidate (inconsistent depths: χ²/dof 9.5) |
| 16.40427 d | 1633 | 2.32 | 8.923 | 20 | candidate (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 55.5) |
| 18.07361 d | 1644 | 2.4 | 8.819 | 19 | candidate (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 58.4; odd/even depths differ by 3.0σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1019 b subtracted; 65,003 points over 1470.42 d, white noise 147.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.503529 d | 29.4 | 8.52 | 18.4 | 902 | unstable (inconsistent depths: χ²/dof 2.2) |
| 0.7280795 d | 21.04 | 5.23 | 14.49 | 1860 | threshold (inconsistent depths: χ²/dof 1.8) |
| 3.007039 d | 31.46 | 7.62 | 13.08 | 444 | alias (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.510, 90% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |
| 0.684543 d | 16.17 | 6.6 | 13.07 | 1980 | threshold (inconsistent depths: χ²/dof 1.8) |
| 4.510671 d | 38.47 | 7.39 | 12.83 | 298 | alias (inconsistent depths: χ²/dof 2.6; secondary eclipse at phase 0.330, 74% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

