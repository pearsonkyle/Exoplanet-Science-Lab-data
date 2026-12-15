# Kepler-1814

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399821831 | 2 | 2 min | 32,169 | 2460480 to 2460533 |
| Kepler | kplr005942808 | 10 | 29 min | 40,345 | 2455185 to 2456391 |

## Kepler-1814 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 280 | folded (SNR 36.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455788.15150 ± 0.00107, P 2.9353635 ± 0.00000902 d, 925 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-1814 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 75 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 1322 | folded (SNR 30.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1429 transits folded at one period: T0 2455788.46541 ± 0.000975, P 0.6262826 ± 0.00000175 d, 355 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1814 b, Kepler-1814 c subtracted; 31,961 points over 53.2487 d, white noise 37680 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.47164 d | 22230 | 1.51 | 6.18 | 3 | candidate |
| 16.83609 d | 28660 | 1.12 | 5.676 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 15.48661 d | 13440 | 2.92 | 5.628 | 4 | candidate |
| 0.5466827 d | 11390 | 0.175 | 5.526 | 82 | alias |
| 0.8504641 d | 12080 | 0.229 | 5.444 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1814 b, Kepler-1814 c subtracted; 40,228 points over 1205.5 d, white noise 535.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.73253 d | 311.8 | 6.39 | 6.842 | 15 | candidate (one transit deviates (epoch 12, 4.3σ; another planet's transit or a gap's edge?)) |
| 25.00826 d | 296.7 | 3.04 | 6.42 | 36 | candidate (one transit deviates (epoch 36, 3.9σ; another planet's transit or a gap's edge?)) |
| 31.84399 d | 367.6 | 2.78 | 6.321 | 24 | candidate |
| 25.66378 d | 200.8 | 4.77 | 5.322 | 32 | candidate |
| 9.591125 d | 139.7 | 3.41 | 5.086 | 91 | alias (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

