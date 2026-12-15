# Kepler-1879

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121944984 | 9 | 30 min, 2 min, 10 min | 117,274 | 2458683 to 2460559 |
| Kepler | kplr006197215 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1879 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | not recovered | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1879 b subtracted; 116,708 points over 1875.84 d, white noise 4146 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.035814 d | 133.4 | 6.52 | 5.197 | 227 | alias (inconsistent depths: χ²/dof 1.5) |
| 0.5179493 d | 128.4 | 3.51 | 5.062 | 446 | alias (inconsistent depths: χ²/dof 1.4) |
| 0.4998465 d | 102.3 | 4.87 | 4.895 | 467 | alias (inconsistent depths: χ²/dof 1.3) |
| 2.585188 d | 264.2 | 3.75 | 4.866 | 91 | alias (one transit deviates (epoch 440, 4.4σ; another planet's transit or a gap's edge?)) |
| 4.658377 d | 371.9 | 3.29 | 4.818 | 53 | candidate (one transit deviates (epoch 241, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** not run.

