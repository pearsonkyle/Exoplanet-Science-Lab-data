# Kepler-885

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011656246 | 16 | 29 min, 59 s | 114,975 | 2454965 to 2456424 |

## Kepler-885 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 65 | folded (SNR 44.1) | — | 0.01450 +0.00025 −0.00025 | 88.45 +0.18 −0.18 | 0.603 +0.042 −0.050 | 22.27 +0.95 −0.94 | 5.071 +0.074 −0.069 | 210 +7 −7 | ok, 68 windows |

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455686.96500 ± 0.00442, P 18.1147847 ± 0.00019 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-885 b folded, Kepler](figures/Kepler-885_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-885 b subtracted; 114,663 points over 1459.45 d, white noise 103.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.61965 d | 78.72 | 2.84 | 6.166 | 14 | candidate |
| 1.505136 d | 18.09 | 0.785 | 5.671 | 24 | alias |
| 5.178871 d | 17.72 | 2.76 | 5.598 | 243 | candidate |
| 6.643794 d | 18.51 | 3.15 | 5.542 | 193 | alias |
| 14.90018 d | 25.63 | 3.49 | 5.391 | 85 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

