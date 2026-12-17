# Kepler-1922

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137548365 | 4 | 2 min | 71,874 | 2460313 to 2460559 |
| Kepler | kplr002717158 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1922 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.33) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | folded (SNR 9.5) | — | 0.01408 +0.00076 −0.00079 | 89.27 +0.50 −0.65 | 0.331 +0.221 −0.222 | 25.24 +2.51 −2.63 | 3.731 +0.324 −0.209 | 198 +22 −22 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455691.31561 ± 0.00389, P 13.2227231 ± 0.000122 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1922 b folded, Kepler](figures/Kepler-1922_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1922 b subtracted; 71,500 points over 246.345 d, white noise 39320 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 3.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.591874 d | 4865 | 2.46 | 9.544 | 168 | threshold (secondary eclipse at phase 0.665, 88% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 0.7891227 d | 5450 | 2.08 | 8.095 | 129 | threshold (secondary eclipse at phase 0.495, 95% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.18484 d | 5502 | 2.6 | 8.055 | 86 | threshold |
| 0.9864233 d | 6207 | 2.03 | 7.976 | 100 | threshold |
| 1.775639 d | 5976 | 2.73 | 7.431 | 56 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1922 b subtracted; 64,614 points over 1459.45 d, white noise 479.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.25319 d | 73.62 | 1.23 | 5.275 | 285 | candidate |
| 2.221453 d | 107.7 | 0.519 | 5.071 | 0 |  (0 transits with data) |
| 2.105554 d | 79.86 | 0.868 | 5.008 | 0 |  (0 transits with data) |
| 7.388699 d | 134.4 | 1.12 | 4.995 | 51 | candidate |
| 0.5942415 d | 59.72 | 0.435 | 4.99 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

