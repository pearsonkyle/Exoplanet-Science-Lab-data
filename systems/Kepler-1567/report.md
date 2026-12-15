# Kepler-1567

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005084171 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1567 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | folded (SNR 7.64) | — | 0.01935 +0.00119 −0.00125 | 89.86 +0.08 −0.08 | 0.323 +0.180 −0.187 | 133.88 +6.04 −6.35 | 8.417 +0.417 −0.539 | 374 +47 −47 | ok, 9 windows |

Kepler: too shallow to time transit by transit; all 9 transits folded at one period: T0 2455768.39571 ± 0.0116, P 153.9792775 ± 0.00465 d, 354 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1567 b folded, Kepler](figures/Kepler-1567_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1567 b subtracted; 62,962 points over 1421.2 d, white noise 521.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.722449 d | 210.2 | 0.616 | 5.837 | 0 |  (0 transits with data) |
| 66.44839 d | 362.7 | 2.05 | 5.755 | 20 | candidate |
| 19.54041 d | 248.3 | 1.26 | 5.666 | 36 | candidate |
| 4.959573 d | 134.4 | 1.06 | 5.518 | 45 | candidate |
| 17.41595 d | 195.8 | 1.61 | 5.437 | 78 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

