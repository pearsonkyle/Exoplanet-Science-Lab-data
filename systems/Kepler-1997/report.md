# Kepler-1997

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009785921 | 11 | 29 min | 41,904 | 2455185 to 2456424 |

## Kepler-1997 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 33 | folded (SNR 10.2) | — | 0.01701 +0.00083 −0.00087 | 89.45 +0.37 −0.52 | 0.329 +0.238 −0.215 | 34.14 +2.29 −3.97 | 5.702 +0.185 −0.153 | 289 +29 −29 | ok, 32 windows |

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455799.76888 ± 0.00597, P 26.7575438 ± 0.000447 d, 258 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1997 b folded, Kepler](figures/Kepler-1997_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1997 b subtracted; 41,764 points over 1238.54 d, white noise 422.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.168519 d | 92.42 | 7.95 | 7.761 | 109 | candidate (inconsistent depths: χ²/dof 2.5) |
| 88.37523 d | 246.6 | 11.5 | 7.643 | 10 | alias (one transit deviates (epoch 6, 4.5σ; another planet's transit or a gap's edge?)) |
| 62.31329 d | 281.4 | 7.22 | 7.398 | 13 | candidate (inconsistent depths: χ²/dof 9.6) |
| 32.03132 d | 180.7 | 7.21 | 7.079 | 26 | candidate (inconsistent depths: χ²/dof 5.0) |
| 66.57774 d | 198.3 | 10.4 | 6.711 | 13 | candidate (inconsistent depths: χ²/dof 4.4; odd/even transits offset by -184.3 min (3.0σ): an eccentric eclipsing binary at 133.1555 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

