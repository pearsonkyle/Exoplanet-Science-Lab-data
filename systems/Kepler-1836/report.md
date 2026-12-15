# Kepler-1836

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005621586 | 14 | 29 min | 54,970 | 2455185 to 2456424 |

## Kepler-1836 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 211 | folded (SNR 22.2) | — | 0.01952 +0.00054 −0.00049 | 88.98 +0.69 −0.86 | 0.231 +0.170 −0.155 | 12.78 +0.47 −0.63 | 3.093 +0.094 −0.071 | 381 +21 −19 | ok, 209 windows |

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455802.14667 ± 0.00259, P 5.2541629 ± 0.0000381 d, 372 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1836 b folded, Kepler](figures/Kepler-1836_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1836 b subtracted; 54,783 points over 1238.54 d, white noise 535.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.0097 d | 241.6 | 1.45 | 5.874 | 67 | candidate |
| 59.75181 d | 469.3 | 1.72 | 5.812 | 16 | candidate |
| 0.5669146 d | 89.25 | 0.307 | 5.278 | 0 |  (0 transits with data) |
| 2.800968 d | 144.2 | 0.574 | 5.257 | 0 |  (0 transits with data) |
| 1.600773 d | 113.2 | 0.517 | 5.173 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

