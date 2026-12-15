# Kepler-1633

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008745553 | 8 | 29 min | 31,350 | 2455003 to 2456391 |

## Kepler-1633 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | folded (SNR 7.36) | — | 0.01143 +0.00092 −0.00099 | 89.39 +0.05 −0.05 | 0.868 +0.031 −0.044 | 81.48 +4.29 −4.60 | 9.189 +0.947 −0.960 | 131 +22 −22 | ok, 8 windows |

Kepler: too shallow to time transit by transit; all 8 transits folded at one period: T0 2455608.41063 ± 0.0138, P 186.4152151 ± 0.00644 d, 96 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1633 b folded, Kepler](figures/Kepler-1633_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1633 b subtracted; 31,250 points over 1388.15 d, white noise 145.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.02537 d | 74.19 | 2.75 | 5.149 | 25 | candidate |
| 32.26071 d | 68.09 | 3.64 | 5.11 | 21 | candidate |
| 6.471839 d | 48.62 | 1.52 | 5.075 | 95 | candidate |
| 91.39652 d | 149 | 2.54 | 5.019 | 6 | candidate (single event: one transit carries 55% of the SNR²) |
| 99.02766 d | 145.6 | 2.22 | 4.998 | 7 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

