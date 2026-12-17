# Kepler-892

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008009350 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-892 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 99 | folded (SNR 33) | — | 0.03210 +0.00085 −0.00096 | 88.97 +0.16 −0.12 | 0.587 +0.052 −0.069 | 32.89 +1.37 −1.25 | 2.712 +0.093 −0.083 | 1031 +56 −61 | ok, 95 windows |

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455691.14124 ± 0.0022, P 13.7519772 ± 0.000072 d, 993 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-892 b folded, Kepler](figures/Kepler-892_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-892 b subtracted; 64,613 points over 1459.45 d, white noise 569.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.43214 d | 707.9 | 1.25 | 6.36 | 9 | candidate |
| 10.8642 d | 172.5 | 2.04 | 5.893 | 123 | candidate |
| 6.930334 d | 163.2 | 1.37 | 5.721 | 149 | alias |
| 4.162922 d | 209.7 | 0.495 | 5.639 | 0 |  (0 transits with data) |
| 3.638176 d | 180.2 | 0.554 | 5.482 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

