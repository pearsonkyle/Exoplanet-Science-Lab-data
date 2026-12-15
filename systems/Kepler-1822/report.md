# Kepler-1822

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006062929 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1822 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 60 | folded (SNR 14.2) | — | 0.01995 +0.00331 −0.00299 | 89.21 +0.52 −0.48 | 0.504 +0.288 −0.334 | 35.89 +1.94 −1.76 | 4.152 +0.572 −1.121 | 398 +143 −110 | ok, 5 windows |

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455693.45311 ± 0.0017, P 22.1334829 ± 0.0000892 d, 540 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1822 b folded, Kepler](figures/Kepler-1822_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1822 b subtracted; 64,576 points over 1459.45 d, white noise 513.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.626917 d | 171.9 | 0.907 | 5.375 | 0 |  (0 transits with data) |
| 2.392607 d | 142 | 0.432 | 5.338 | 0 |  (0 transits with data) |
| 2.646837 d | 114.9 | 0.694 | 5.251 | 0 |  (0 transits with data) |
| 10.5194 d | 140.9 | 1.87 | 5.235 | 125 | candidate |
| 13.63071 d | 210.1 | 1.06 | 5.195 | 16 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

