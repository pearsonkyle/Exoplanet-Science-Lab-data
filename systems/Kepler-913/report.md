# Kepler-913

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006543893 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-913 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 111 | folded (SNR 27.1) | — | 0.02720 +0.00067 −0.00062 | 89.63 +0.25 −0.23 | 0.183 +0.109 −0.124 | 27.99 +0.45 −0.50 | 2.833 +0.041 −0.047 | 740 +37 −34 | ok, 105 windows |

Kepler: too shallow to time transit by transit; all 119 transits folded at one period: T0 2455809.52809 ± 0.0023, P 10.2967604 ± 0.0000663 d, 788 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-913 b folded, Kepler](figures/Kepler-913_b_kepler_fold.svg)

## Kepler-913 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 193 | folded (SNR 14) | — | 0.01857 +0.00086 −0.00082 | 89.58 +0.30 −0.39 | 0.143 +0.132 −0.099 | 19.27 +0.35 −0.35 | 2.364 +0.052 −0.069 | 345 +33 −30 | ok, 98 windows |

Kepler: too shallow to time transit by transit; all 208 transits folded at one period: T0 2455804.43403 ± 0.00199, P 5.9391748 ± 0.000033 d, 332 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-913 c folded, Kepler](figures/Kepler-913_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-913 b, Kepler-913 c subtracted; 54,786 points over 1238.54 d, white noise 625.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.806798 d | 181.8 | 2.2 | 9.449 | 298 | threshold |
| 7.613639 d | 190.4 | 2.37 | 7.302 | 150 | alias |
| 19.03425 d | 266.1 | 2.5 | 6.724 | 61 | alias |
| 11.42017 d | 229.3 | 1.94 | 6.507 | 101 | alias |
| 41.05473 d | 362.8 | 2.43 | 6 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

