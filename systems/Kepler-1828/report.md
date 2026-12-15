# Kepler-1828

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137638020 | 2 | 2 min | 35,753 | 2460313 to 2460367 |
| Kepler | kplr001872821 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1828 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 16.1) | — | 0.01669 +0.00060 −0.00058 | 89.28 +0.43 −0.39 | 0.294 +0.141 −0.173 | 23.26 +0.89 −1.03 | 3.260 +0.114 −0.093 | 279 +20 −19 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 142 transits folded at one period: T0 2455697.09497 ± 0.00267, P 10.2737868 ± 0.0000651 d, 280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1828 b folded, Kepler](figures/Kepler-1828_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1828 b subtracted; 35,543 points over 54.5766 d, white noise 27760 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.541816 d | 10120 | 4.52 | 10.9 | 14 | threshold (secondary eclipse at phase 0.876, 69% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 0.5906253 d | 2784 | 6.9 | 10.35 | 88 | alias (inconsistent depths: χ²/dof 2.1) |
| 1.772499 d | 6634 | 4.27 | 9.437 | 29 | alias (odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (10124 and 2948 ppm): an eclipsing binary at 3.5450 d?; secondary eclipse at phase 0.753, 78% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 14.16896 d | 13710 | 5.09 | 8.767 | 4 | alias |
| 7.085721 d | 10690 | 4.45 | 8.732 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1828 b subtracted; 64,612 points over 1459.41 d, white noise 429.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.95537 d | 163.7 | 0.72 | 5.695 | 0 |  (0 transits with data) |
| 9.647094 d | 126.5 | 1.62 | 5.568 | 131 | unstable |
| 9.060988 d | 132.4 | 1.35 | 5.544 | 109 | candidate |
| 2.969087 d | 113.1 | 0.595 | 5.43 | 0 |  (0 transits with data) |
| 6.72571 d | 97.69 | 1.82 | 5.382 | 188 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

