# Kepler-1696

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006619815 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1696 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 20 | folded (SNR 12.5) | — | 0.02035 +0.00078 −0.00094 | 89.45 +0.16 −0.13 | 0.543 +0.086 −0.130 | 57.01 +3.92 −4.16 | 7.657 +0.232 −0.243 | 414 +32 −37 | ok, 20 windows |

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455724.37402 ± 0.00641, P 65.9398825 ± 0.001 d, 369 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1696 b folded, Kepler](figures/Kepler-1696_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1696 b subtracted; 64,564 points over 1459.45 d, white noise 447.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.71481 d | 223.3 | 1.65 | 5.728 | 50 | candidate |
| 5.683115 d | 116.7 | 1.08 | 5.238 | 41 | candidate |
| 13.30125 d | 146.3 | 1.69 | 5.233 | 92 | alias |
| 23.00264 d | 131.1 | 3.34 | 5.13 | 58 | candidate |
| 11.8677 d | 115.6 | 2.1 | 4.961 | 112 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

