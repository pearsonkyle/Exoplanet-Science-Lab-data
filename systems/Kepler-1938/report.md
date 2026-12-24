# Kepler-1938

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171972797 | 4 | 2 min | 74,113 | 2460313 to 2460559 |
| Kepler | kplr005906694 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1938 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 10.9) | — | 0.16023 +0.00188 −0.00351 | 88.69 +0.15 −0.15 | 0.655 +0.049 −0.056 | 28.61 +1.28 −1.33 | 3.337 +0.150 −0.134 | 25674 +604 −1111 | ok, 8 windows |
| Kepler | 103 | folded (SNR 10.7) | — | 0.01793 +0.00086 −0.00096 | 89.09 +0.37 −0.30 | 0.445 +0.119 −0.171 | 28.00 +1.22 −1.40 | 3.265 +0.143 −0.151 | 322 +31 −33 | ok, 102 windows |

TESS: too shallow to time transit by transit; all 10 transits folded at one period: T0 2460437.06751 ± 0.00198, P 13.0488568 ± 0.000363 d, 19200 ppm in the fold.

Kepler: too shallow to time transit by transit; all 111 transits folded at one period: T0 2455695.62485 ± 0.00241, P 13.0624262 ± 0.0000747 d, 303 ppm in the fold.

TESS fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1938 b folded, TESS](figures/Kepler-1938_b_tess_fold.svg)

![Kepler-1938 b folded, Kepler](figures/Kepler-1938_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1938 b subtracted; 73,793 points over 246.347 d, white noise 25000 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.86. Listed: 2.00735 d (36230 ppm, SNR 56.21, 50 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.00735 d | 36230 | 2.43 | 56.21 | 50 | threshold (inconsistent depths: χ²/dof 31.8; secondary eclipse at phase 0.496, 22% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |
| 1.003695 d | 22370 | 2.36 | 48.82 | 100 | alias (inconsistent depths: χ²/dof 28.1; odd/even depths differ by 31.3σ; odd/even depths differ by 31.3σ (36907 and 8243 ppm): an eclipsing binary at 2.0074 d?) |
| 4.014771 d | 36890 | 2.38 | 40.57 | 25 | alias (inconsistent depths: χ²/dof 36.4; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (33551 and 40219 ppm): an eclipsing binary at 8.0295 d?; secondary eclipse at phase 0.498, 95% of the transit's depth (SNR 37.8): a companion that bright is a star (eclipsing binary)) |
| 6.022175 d | 41120 | 2.15 | 35.95 | 17 | alias (inconsistent depths: χ²/dof 36.2; secondary eclipse at phase 0.668, 88% of the transit's depth (SNR 32.4): a companion that bright is a star (eclipsing binary)) |
| 0.501839 d | 11890 | 1.89 | 34.64 | 205 | alias (inconsistent depths: χ²/dof 20.9; odd/even depths differ by 35.8σ; odd/even depths differ by 35.5σ (24515 and 151 ppm): an eclipsing binary at 1.0037 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1938 b subtracted; 64,396 points over 1459.45 d, white noise 378.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.5. Listed: 85.85328 d (1008 ppm, SNR 17.4, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.1712 d | 1191 | 7.11 | 31.17 | 36 | residue (inconsistent depths: χ²/dof 29.4; odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (1448 and 964 ppm): an eclipsing binary at 78.3424 d?; secondary eclipse at phase 0.326, 48% of the transit's depth (SNR 14.6): a companion that bright is a star (eclipsing binary)) |
| 78.34131 d | 1542 | 6.28 | 27.11 | 17 | residue (inconsistent depths: χ²/dof 39.8; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (1170 and 1868 ppm): an eclipsing binary at 156.6826 d?; secondary eclipse at phase 0.500, 64% of the transit's depth (SNR 18.2): a companion that bright is a star (eclipsing binary)) |
| 19.58596 d | 602.7 | 7.27 | 22.37 | 71 | residue (inconsistent depths: χ²/dof 22.2; odd/even depths differ by 21.5σ; odd/even depths differ by 20.6σ (1180 and 66 ppm): an eclipsing binary at 39.1719 d?; secondary eclipse at phase 0.652, 42% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 85.85328 d | 1008 | 5.67 | 17.4 | 17 | threshold (inconsistent depths: χ²/dof 33.3) |
| 99.27209 d | 1123 | 6.24 | 16.14 | 11 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 70.0; odd/even depths differ by 8.7σ; odd/even depths differ by 8.7σ (1756 and 550 ppm): an eclipsing binary at 198.5442 d?; secondary eclipse at phase 0.421, 68% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
