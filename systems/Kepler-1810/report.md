# Kepler-1810

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr002854181 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1810 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 14 | folded (SNR 22.9) | — | 0.04012 +0.00143 −0.00125 | 89.48 +0.03 −0.03 | 0.865 +0.017 −0.020 | 95.12 +4.48 −4.08 | 4.695 +0.138 −0.141 | 1610 +117 −99 | ok, 14 windows |

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455649.97741 ± 0.00369, P 101.1319305 ± 0.000886 d, 1240 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1810 b folded, Kepler](figures/Kepler-1810_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1810 b subtracted; 64,602 points over 1459.45 d, white noise 532.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Listed: 12.83491 d (258.4 ppm, SNR 8.857, 100 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.83491 d | 258.4 | 2.02 | 8.857 | 100 | threshold |
| 38.5048 d | 393.2 | 1.97 | 7.703 | 33 | alias |
| 25.66996 d | 266.7 | 2.21 | 6.82 | 51 | alias |
| 19.25242 d | 278 | 1.38 | 6.454 | 53 | alias (odd/even depths differ by 3.5σ; odd/even depths differ by 4.4σ (90 and 468 ppm): an eclipsing binary at 38.5048 d?) |
| 51.33748 d | 474.9 | 1.13 | 5.935 | 8 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

