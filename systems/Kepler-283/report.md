# Kepler-283

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010604335 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-283 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 125 | folded (SNR 38.7) | — | 0.03561 +0.00147 −0.00155 | 88.44 +0.14 −0.13 | 0.746 +0.042 −0.042 | 27.43 +1.18 −1.05 | 2.198 +0.090 −0.097 | 1268 +107 −108 | ok, 28 windows |

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455691.75779 ± 0.00155, P 11.0081765 ± 0.0000405 d, 1230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-283 b folded, Kepler](figures/Kepler-283_b_kepler_fold.svg)

## Kepler-283 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 14 | folded (SNR 11.6) | — | 0.02636 +0.00127 −0.00142 | 89.65 +0.04 −0.03 | 0.696 +0.042 −0.053 | 114.67 +4.92 −4.56 | 4.647 +0.209 −0.165 | 695 +68 −73 | ok, 14 windows |

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455655.52958 ± 0.00408, P 92.7512389 ± 0.000898 d, 632 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-283 c folded, Kepler](figures/Kepler-283_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-283 b, Kepler-283 c subtracted; 64,584 points over 1459.45 d, white noise 554.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7143646 d | 44.52 | 7.01 | 11.57 | 1889 | threshold |
| 1.428724 d | 51.5 | 5.76 | 8.56 | 939 | alias (secondary eclipse at phase 0.476, 90% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 2.143127 d | 54.11 | 6.12 | 7.584 | 629 | alias |
| 83.37944 d | 482.1 | 3.28 | 7.074 | 13 | candidate (single event: one transit carries 55% of the SNR²) |
| 5.001027 d | 110.8 | 3.02 | 6.916 | 265 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

