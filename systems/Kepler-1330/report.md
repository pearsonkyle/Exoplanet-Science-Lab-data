# Kepler-1330

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004831728 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1330 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 135 | folded (SNR 20.5) | — | 0.01776 +0.00056 −0.00053 | 85.52 +0.32 −0.36 | 0.854 +0.017 −0.020 | 10.93 +0.60 −0.60 | 3.927 +0.087 −0.081 | 316 +20 −19 | ok, 135 windows |

Kepler: too shallow to time transit by transit; all 145 transits folded at one period: T0 2455695.86031 ± 0.00333, P 10.1076951 ± 0.00008 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1330 b folded, Kepler](figures/Kepler-1330_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1330 b subtracted; 64,596 points over 1459.45 d, white noise 311 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.095736 d | 97.46 | 2.14 | 7.946 | 187 | threshold |
| 14.19159 d | 117.7 | 2.09 | 6.734 | 93 | alias |
| 51.62185 d | 203.8 | 2.52 | 6.408 | 23 | candidate |
| 17.2081 d | 104.2 | 2.43 | 5.832 | 77 | candidate |
| 8.721449 d | 105.9 | 1.05 | 5.411 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

