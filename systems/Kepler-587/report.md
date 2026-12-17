# Kepler-587

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158838923 | 3 | 2 min | 45,798 | 2460480 to 2460559 |
| Kepler | kplr010266615 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-587 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 124 | folded (SNR 27.4) | — | 0.02301 +0.00069 −0.00068 | 88.22 +0.14 −0.15 | 0.757 +0.030 −0.037 | 24.28 +1.01 −1.04 | 2.363 +0.095 −0.060 | 529 +32 −31 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455692.54220 ± 0.00199, P 10.9402573 ± 0.0000515 d, 451 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-587 b folded, Kepler](figures/Kepler-587_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-587 b subtracted; 45,527 points over 79.318 d, white noise 17710 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.535541 d | 4211 | 2.46 | 5.228 | 8 | candidate |
| 3.146585 d | 5796 | 0.478 | 5.202 | 22 | candidate |
| 6.516288 d | 5566 | 1.03 | 5.029 | 10 | candidate |
| 4.673366 d | 3067 | 2.37 | 5.027 | 15 | candidate |
| 6.654081 d | 6382 | 1 | 4.974 | 8 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-587 b subtracted; 64,597 points over 1459.45 d, white noise 308.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.43119 d | 210.9 | 3.95 | 6.791 | 19 | candidate |
| 80.49235 d | 217.4 | 3.9 | 6.326 | 15 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 10, 6.8σ; another planet's transit or a gap's edge?)) |
| 9.359165 d | 106.7 | 1.61 | 5.944 | 140 | candidate |
| 2.023333 d | 54.12 | 1.14 | 5.511 | 217 | candidate |
| 4.98093 d | 68.67 | 1.75 | 5.497 | 268 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

