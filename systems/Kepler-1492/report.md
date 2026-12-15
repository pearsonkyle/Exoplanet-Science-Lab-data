# Kepler-1492

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121660826 | 4 | 2 min | 68,738 | 2460313 to 2460533 |
| Kepler | kplr005780930 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1492 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 18.2) | — | 0.01571 +0.00048 −0.00053 | 89.43 +0.22 −0.15 | 0.389 +0.088 −0.141 | 39.51 +1.48 −1.61 | 3.048 +0.060 −0.069 | 247 +15 −16 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455701.71159 ± 0.00262, P 16.7524185 ± 0.000104 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1492 b folded, Kepler](figures/Kepler-1492_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1492 b subtracted; 68,333 points over 220.275 d, white noise 12380 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.26081 d | 5397 | 1.18 | 6.086 | 8 | candidate |
| 17.19349 d | 7269 | 0.704 | 5.575 | 6 | unstable |
| 7.450012 d | 4631 | 0.822 | 5.57 | 13 | candidate |
| 13.27153 d | 6239 | 0.917 | 5.462 | 6 | candidate |
| 1.417158 d | 1880 | 0.873 | 5.44 | 71 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1492 b subtracted; 64,543 points over 1459.45 d, white noise 228.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.44062 d | 211.9 | 4.15 | 8.2 | 14 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 9.1σ; another planet's transit or a gap's edge?)) |
| 11.57036 d | 77.41 | 2.93 | 7.223 | 112 | threshold (inconsistent depths: χ²/dof 2.1) |
| 92.57148 d | 178.2 | 5.08 | 7.099 | 11 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 10, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ) |
| 33.56415 d | 103.5 | 3.63 | 6.608 | 40 | alias |
| 3.858931 d | 41.52 | 2.43 | 6.089 | 347 | candidate (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

