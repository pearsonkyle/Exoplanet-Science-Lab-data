# Kepler-1087

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271353794 | 9 | 30 min, 10 min, 2 min | 84,729 | 2458683 to 2460559 |
| Kepler | kplr009473078 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1087 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 328 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |
| Kepler | 1937 | folded (SNR 27.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2068 transits folded at one period: T0 2455688.86014 ± 0.00146, P 0.6938414 ± 0.00000239 d, 41 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1087 b subtracted; 84,307 points over 1875.84 d, white noise 3904 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 72.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.57309 d | 5290 | 4.79 | 34.84 | 14 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 2931.7; odd/even transits offset by -33.7 min (5.8σ): an eccentric eclipsing binary at 33.1462 d?; secondary eclipse at phase 0.938, 76% of the transit's depth (SNR 28.4): a companion that bright is a star (eclipsing binary)) |
| 0.518088 d | 772.7 | 5.25 | 33.99 | 449 | alias (inconsistent depths: χ²/dof 352.1; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (648 and 908 ppm): an eclipsing binary at 1.0362 d?) |
| 0.501528 d | 844.8 | 4.22 | 33.61 | 462 | candidate (inconsistent depths: χ²/dof 364.9; odd/even depths differ by 12.1σ; odd/even depths differ by 11.3σ (653 and 1221 ppm): an eclipsing binary at 1.0031 d?; odd/even transits offset by -86.5 min (17.1σ): an eccentric eclipsing binary at 1.0031 d?) |
| 13.54195 d | 5143 | 4.12 | 32.24 | 15 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 2625.8; odd/even depths differ by 9.4σ; odd/even depths differ by 9.1σ (7166 and 4132 ppm): an eclipsing binary at 27.0839 d?; secondary eclipse at phase 0.924, 58% of the transit's depth (SNR 22.0): a companion that bright is a star (eclipsing binary)) |
| 15.59279 d | 4328 | 4.32 | 31.11 | 15 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 2828.2; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (3746 and 5272 ppm): an eclipsing binary at 31.1856 d?; secondary eclipse at phase 0.064, 77% of the transit's depth (SNR 25.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1087 b subtracted; 65,065 points over 1470.42 d, white noise 103 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.45505 d | 77.65 | 3.59 | 7.172 | 18 | residue |
| 95.78272 d | 100.4 | 2.64 | 7.069 | 14 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 3, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (147 and 54 ppm): an eclipsing binary at 191.5654 d?) |
| 34.47873 d | 46.07 | 4.08 | 6.65 | 38 | candidate |
| 2.637068 d | 26.63 | 0.77 | 6.239 | 0 |  (0 transits with data) |
| 10.22055 d | 30.8 | 2.19 | 6.098 | 132 | candidate (one transit deviates (epoch 88, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

