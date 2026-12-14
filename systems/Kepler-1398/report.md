# Kepler-1398

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011090556 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1398 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 485 | folded (SNR 14.8) | — | 0.00685 +0.00024 −0.00024 | 88.45 +1.07 −1.19 | 0.173 +0.129 −0.119 | 6.46 +0.19 −0.22 | 3.256 +0.098 −0.085 | 47 +3 −3 | ok, 478 windows |

Kepler: too shallow to time transit by transit; all 517 transits folded at one period: T0 2455695.34537 ± 0.00289, P 2.7881862 ± 0.0000191 d, 45.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1398 b folded, Kepler](figures/Kepler-1398_b_kepler_fold.svg)

## Kepler-1398 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 330 | folded (SNR 12.9) | — | 0.00686 +0.00032 −0.00030 | 88.02 +1.19 −1.26 | 0.299 +0.176 −0.177 | 8.59 +0.35 −0.36 | 3.507 +0.176 −0.192 | 47 +4 −4 | ok, 321 windows |

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455694.56298 ± 0.00299, P 4.1382896 ± 0.0000294 d, 47.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1398 c folded, Kepler](figures/Kepler-1398_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1398 b, Kepler-1398 c subtracted; 64,578 points over 1459.45 d, white noise 154.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.061624 d | 53.23 | 1.12 | 5.991 | 45 | candidate |
| 2.849842 d | 51.29 | 0.401 | 5.71 | 0 |  (0 transits with data) |
| 2.485072 d | 24.28 | 1.52 | 5.707 | 524 | alias |
| 4.734037 d | 28.92 | 1.88 | 5.478 | 282 | alias |
| 1.057455 d | 34.78 | 0.259 | 5.207 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

