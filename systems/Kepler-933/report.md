# Kepler-933

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159099716 | 2 | 2 min | 30,653 | 2460480 to 2460533 |
| Kepler | kplr007815744 | 9 | 29 min | 33,444 | 2454965 to 2456424 |

## Kepler-933 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 22.2) | — | 0.02481 +0.00077 −0.00064 | 89.53 +0.32 −0.38 | 0.228 +0.165 −0.155 | 27.63 +0.87 −1.36 | 3.908 +0.084 −0.094 | 615 +39 −31 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455700.15634 ± 0.00336, P 14.2044014 ± 0.000113 d, 624 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-933 b folded, Kepler](figures/Kepler-933_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-933 b subtracted; 30,461 points over 53.249 d, white noise 34490 ppm; periods 0.5 to 26.625 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.87263 d | 15560 | 2.15 | 5.649 | 4 | candidate |
| 2.157368 d | 13480 | 0.61 | 5.425 | 19 | candidate |
| 4.314772 d | 16370 | 0.767 | 4.907 | 8 | alias |
| 1.043058 d | 7080 | 0.823 | 4.895 | 41 | candidate |
| 6.872234 d | 17920 | 0.759 | 4.892 | 7 | alias (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-933 b subtracted; 33,332 points over 1459.45 d, white noise 519.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.529876 d | 185.7 | 0.57 | 6.042 | 0 |  (0 transits with data) |
| 1.268905 d | 156.8 | 0.362 | 5.69 | 0 |  (0 transits with data) |
| 1.116067 d | 133.1 | 0.435 | 5.649 | 0 |  (0 transits with data) |
| 4.85147 d | 192.7 | 0.82 | 5.418 | 0 |  (0 transits with data) |
| 7.471216 d | 187.2 | 1.23 | 5.319 | 53 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

