# Kepler-1229

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273373582 | 6 | 2 min, 3 min | 91,226 | 2459420 to 2460559 |
| Kepler | kplr010027247 | 16 | 29 min, 59 s | 274,156 | 2454965 to 2456391 |

## Kepler-1229 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | folded (SNR 9.01) | — | 0.02115 +0.00116 −0.00117 | 89.86 +0.08 −0.08 | 0.317 +0.163 −0.195 | 132.92 +6.58 −7.22 | 4.794 +0.208 −0.197 | 447 +50 −48 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455716.90490 ± 0.00555, P 86.8312128 ± 0.00117 d, 441 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1229 b folded, Kepler](figures/Kepler-1229_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1229 b subtracted; 90,831 points over 1139.21 d, white noise 34710 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.26. Listed: 0.8100816 d (4597 ppm, SNR 12.48, 184 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8100816 d | 4597 | 1.93 | 12.48 | 184 | threshold (inconsistent depths: χ²/dof 2.1; secondary eclipse at phase 0.513, 79% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 0.6075612 d | 3694 | 1.75 | 11.23 | 250 | threshold (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.661, 88% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 1.215111 d | 4223 | 2.21 | 10.06 | 123 | threshold (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.340, 82% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 1.620161 d | 5087 | 1.94 | 9.932 | 94 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.755, 80% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.0126 d | 3616 | 2.07 | 9.136 | 148 | threshold (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.185, 78% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1229 b subtracted; 273,395 points over 1426.42 d, white noise 475.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5887131 d | 116 | 4.76 | 27.39 | 1629 | threshold |
| 1.177447 d | 122.2 | 4.65 | 20.15 | 815 | alias (secondary eclipse at phase 0.521, 85% of the transit's depth (SNR 17.2): a companion that bright is a star (eclipsing binary)) |
| 1.766127 d | 125.2 | 4.48 | 16.53 | 544 | alias (secondary eclipse at phase 0.652, 91% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 2.354916 d | 115 | 4.95 | 13.91 | 413 | alias (secondary eclipse at phase 0.744, 97% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 2.943597 d | 160.3 | 3.21 | 13.65 | 326 | alias (secondary eclipse at phase 0.204, 87% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

