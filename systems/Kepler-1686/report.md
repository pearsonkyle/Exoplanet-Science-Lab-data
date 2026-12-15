# Kepler-1686

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63005636 | 9 | 30 min, 10 min, 2 min | 89,415 | 2458683 to 2460559 |
| Kepler | kplr006605493 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1686 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 146 | folded (SNR 16.1) | — | 0.01001 +0.00034 −0.00038 | 88.02 +0.39 −0.30 | 0.586 +0.060 −0.092 | 16.98 +0.94 −0.89 | 3.454 +0.133 −0.108 | 100 +7 −7 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455695.57148 ± 0.003, P 9.3098896 ± 0.0000663 d, 90.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1686 b folded, Kepler](figures/Kepler-1686_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1686 b subtracted; 89,021 points over 1875.84 d, white noise 7499 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.76049 d | 4079 | 8.09 | 7.061 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 84.87528 d | 5624 | 4.89 | 6.675 | 3 | candidate |
| 72.24659 d | 2840 | 8.83 | 6.574 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 56.20179 d | 2762 | 7.44 | 5.914 | 5 | candidate (single event: one transit carries 58% of the SNR²) |
| 43.60274 d | 3806 | 5.82 | 5.762 | 4 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1686 b subtracted; 64,581 points over 1459.45 d, white noise 158.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.27604 d | 165.1 | 1.53 | 6.525 | 16 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 13, 6.2σ; another planet's transit or a gap's edge?)) |
| 14.76145 d | 64.13 | 1.44 | 5.899 | 84 | candidate |
| 5.840062 d | 75.85 | 0.401 | 5.777 | 0 |  (0 transits with data) |
| 1.93311 d | 28.16 | 0.859 | 5.498 | 0 |  (0 transits with data) |
| 0.5028245 d | 27.52 | 0.223 | 5.357 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

