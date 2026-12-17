# Kepler-864

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164836049 | 5 | 2 min | 80,766 | 2460313 to 2460559 |
| Kepler | kplr009636135 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-864 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 27.7) | — | 0.02059 +0.00054 −0.00055 | 87.52 +1.30 −0.89 | 0.460 +0.116 −0.221 | 10.63 +0.93 −0.85 | 3.832 +0.067 −0.067 | 424 +23 −22 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 249 transits folded at one period: T0 2455695.13606 ± 0.00335, P 5.8337538 ± 0.0000464 d, 387 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-864 b folded, Kepler](figures/Kepler-864_b_kepler_fold.svg)

## Kepler-864 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 550 | folded (SNR 13.4) | — | 0.01241 +0.00057 −0.00053 | 85.50 +2.43 −1.73 | 0.462 +0.134 −0.236 | 5.89 +0.48 −0.44 | 2.815 +0.165 −0.124 | 154 +15 −13 | ok, 540 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 594 transits folded at one period: T0 2455693.29005 ± 0.00238, P 2.4215258 ± 0.0000137 d, 144 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-864 c folded, Kepler](figures/Kepler-864_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-864 b, Kepler-864 c subtracted; 80,330 points over 246.343 d, white noise 46900 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.90356 d | 30710 | 1.83 | 6.044 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 12.20633 d | 19380 | 0.743 | 5.529 | 10 | candidate |
| 22.39958 d | 11990 | 3.71 | 5.527 | 5 | candidate (single event: one transit carries 66% of the SNR²) |
| 7.168454 d | 11200 | 1.5 | 5.447 | 15 | candidate |
| 26.85904 d | 18770 | 1.74 | 4.811 | 4 | candidate (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-864 b, Kepler-864 c subtracted; 64,589 points over 1459.45 d, white noise 520.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.09032 d | 140 | 2.99 | 5.486 | 90 | alias |
| 0.765834 d | 119.6 | 0.193 | 5.196 | 0 |  (0 transits with data) |
| 1.298463 d | 98.6 | 0.411 | 4.884 | 0 |  (0 transits with data) |
| 0.5742174 d | 84.84 | 0.242 | 4.848 | 0 |  (0 transits with data) |
| 6.751888 d | 104.3 | 1.87 | 4.825 | 198 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

