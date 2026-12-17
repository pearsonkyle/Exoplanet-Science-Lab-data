# Kepler-1883

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006606438 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1883 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 12 | folded (SNR 14.7) | — | 0.02977 +0.00121 −0.00113 | 89.53 +0.05 −0.06 | 0.803 +0.035 −0.043 | 98.00 +7.58 −7.08 | 5.206 +0.148 −0.159 | 886 +74 −66 | ok, 12 windows |

Kepler: too shallow to time transit by transit; all 12 transits folded at one period: T0 2455777.21925 ± 0.00426, P 103.4268764 ± 0.00123 d, 715 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1883 b folded, Kepler](figures/Kepler-1883_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1883 b subtracted; 54,770 points over 1238.54 d, white noise 462.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.00902 d | 183.2 | 0.662 | 6.813 | 0 |  (0 transits with data) |
| 5.019904 d | 161.7 | 0.774 | 5.889 | 0 |  (0 transits with data) |
| 66.34424 d | 334.6 | 2.44 | 5.849 | 17 | candidate |
| 33.2272 d | 260.3 | 1.91 | 5.83 | 35 | candidate |
| 15.90241 d | 255.4 | 0.891 | 5.592 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

