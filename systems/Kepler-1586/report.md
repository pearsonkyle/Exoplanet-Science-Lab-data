# Kepler-1586

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273866337 | 9 | 30 min, 10 min, 2 min | 84,978 | 2458683 to 2460559 |
| Kepler | kplr008773015 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1586 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 13.5) | — | 0.00785 +0.00029 −0.00030 | 89.37 +0.41 −0.42 | 0.281 +0.160 −0.178 | 25.41 +1.03 −1.38 | 4.514 +0.120 −0.146 | 62 +5 −5 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455682.81864 ± 0.00402, P 15.6048410 ± 0.000148 d, 60.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1586 b folded, Kepler](figures/Kepler-1586_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1586 b subtracted; 84,564 points over 1875.84 d, white noise 3258 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.20284 d | 77860 | 0.508 | 24.62 | 0 |  (0 transits with data) |
| 70.1763 d | 78020 | 0.508 | 24.59 | 0 |  (0 transits with data) |
| 93.37114 d | 28330 | 0.516 | 15.91 | 1 |  (1 transit with data) |
| 79.26847 d | 31230 | 0.425 | 15.85 | 1 |  (1 transit with data) |
| 95.89225 d | 27270 | 0.425 | 14.77 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1586 b subtracted; 65,042 points over 1470.42 d, white noise 115 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Listed: 6.319149 d (28.95 ppm, SNR 8.727, 217 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.319149 d | 28.95 | 3.47 | 8.727 | 217 | threshold |
| 18.95732 d | 40.56 | 3.45 | 7.065 | 72 | alias |
| 44.23212 d | 65.48 | 2.93 | 6.878 | 30 | candidate |
| 10.27952 d | 27.8 | 3.32 | 6.452 | 134 | candidate |
| 12.63838 d | 29.42 | 3.55 | 6.367 | 109 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
