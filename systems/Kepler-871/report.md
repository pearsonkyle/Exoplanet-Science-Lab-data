# Kepler-871

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007690844 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-871 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 61 | folded (SNR 26.3) | — | 0.02644 +0.00076 −0.00085 | 88.63 +0.28 −0.24 | 0.636 +0.062 −0.094 | 26.63 +2.24 −1.79 | 5.098 +0.109 −0.099 | 699 +41 −44 | ok, 61 windows |

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455696.99393 ± 0.00405, P 22.0457231 ± 0.000212 d, 649 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-871 b folded, Kepler](figures/Kepler-871_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-871 b subtracted; 64,571 points over 1459.45 d, white noise 521.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.880933 d | 172.4 | 0.424 | 5.782 | 0 |  (0 transits with data) |
| 13.76541 d | 210.6 | 1.2 | 5.479 | 42 | candidate |
| 0.6144471 d | 88.67 | 0.28 | 5.33 | 0 |  (0 transits with data) |
| 2.454231 d | 112.2 | 0.674 | 5.242 | 0 |  (0 transits with data) |
| 2.424023 d | 94.66 | 0.898 | 5.119 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

