# Kepler-1874

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158219569 | 3 | 2 min | 47,155 | 2460480 to 2460559 |
| Kepler | kplr007877978 | 20 | 29 min, 59 s | 403,928 | 2454965 to 2456424 |

## Kepler-1874 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 17.6) | — | 0.02596 +0.00107 −0.00107 | 89.35 +0.05 −0.05 | 0.825 +0.031 −0.038 | 72.91 +3.46 −3.11 | 3.607 +0.235 −0.202 | 674 +57 −54 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455715.02988 ± 0.00276, P 56.5734990 ± 0.000371 d, 530 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1874 b folded, Kepler](figures/Kepler-1874_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1874 b subtracted; 46,894 points over 79.3177 d, white noise 15850 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.86618 d | 7578 | 3.03 | 7.208 | 4 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?)) |
| 37.92661 d | 12870 | 3.46 | 6.639 | 1 |  (1 transit with data) |
| 33.55725 d | 9107 | 4.98 | 6.456 | 1 |  (1 transit with data) |
| 13.91782 d | 4223 | 6.19 | 6.368 | 5 | candidate (single event: one transit carries 63% of the SNR²) |
| 16.71664 d | 7856 | 2.53 | 6.298 | 3 | candidate (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1874 b subtracted; 402,850 points over 1459.39 d, white noise 329.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.10772 d | 195.3 | 1.76 | 6.735 | 43 | candidate (one transit deviates (epoch 34, 5.7σ; another planet's transit or a gap's edge?)) |
| 17.64601 d | 97.94 | 3.43 | 6.069 | 69 | alias |
| 35.28918 d | 180.6 | 1.69 | 5.683 | 36 | alias (one transit deviates (epoch 25, -3.4σ; another planet's transit or a gap's edge?)) |
| 46.42696 d | 136 | 3.7 | 5.545 | 27 | candidate |
| 9.849848 d | 87.04 | 1.96 | 5.458 | 125 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

