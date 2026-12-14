# Kepler-1195

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120252007 | 3 | 2 min | 50,512 | 2460313 to 2460533 |
| Kepler | kplr005599774 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1195 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 19.2) | — | 0.02777 +0.00136 −0.00143 | 88.23 +0.33 −0.31 | 0.696 +0.064 −0.086 | 22.43 +1.96 −1.66 | 2.179 +0.096 −0.082 | 771 +77 −77 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 136 transits folded at one period: T0 2455676.93677 ± 0.0017, P 8.4963790 ± 0.0000352 d, 709 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1195 b folded, Kepler](figures/Kepler-1195_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1195 b subtracted; 50,190 points over 220.278 d, white noise 46340 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.20703 d | 21920 | 0.647 | 6.058 | 12 | alias |
| 12.51764 d | 21260 | 1.16 | 5.978 | 7 | candidate |
| 4.31155 d | 12380 | 1.37 | 5.723 | 16 | candidate |
| 26.27218 d | 15030 | 5 | 5.708 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 6.364619 d | 21490 | 0.524 | 5.43 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1195 b subtracted; 50,020 points over 1426.41 d, white noise 704.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.944891 d | 415.1 | 0.323 | 5.779 | 0 |  (0 transits with data) |
| 68.93025 d | 835.2 | 0.869 | 5.025 | 0 |  (0 transits with data) |
| 5.628334 d | 295.9 | 0.451 | 4.747 | 0 |  (0 transits with data) |
| 28.64612 d | 329.5 | 1.72 | 4.691 | 37 | alias (one transit deviates (epoch 4, 5.8σ; another planet's transit or a gap's edge?)) |
| 42.8176 d | 397.4 | 1.81 | 4.556 | 22 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

