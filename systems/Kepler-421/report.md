# Kepler-421

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008800954 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-421 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 1.77 | 0.04921 +0.00027 −0.00028 | 89.99 +0.01 −0.01 | 0.063 +0.055 −0.043 | 353.65 +1.80 −2.50 | 15.687 +0.069 −0.065 | 2422 +26 −27 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no useful velocities.

![Kepler-421 b folded, Kepler](figures/Kepler-421_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-421 b subtracted; 65,006 points over 1470.42 d, white noise 123.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.190917 d | 47.13 | 0.642 | 6.156 | 0 |  (0 transits with data) |
| 37.09751 d | 88.06 | 1.34 | 6.023 | 24 | alias (one transit deviates (epoch 14, -3.6σ; another planet's transit or a gap's edge?)) |
| 10.19967 d | 41.03 | 1.47 | 5.791 | 127 | candidate |
| 35.73747 d | 56.23 | 2.66 | 5.767 | 39 | candidate |
| 2.343979 d | 33.48 | 0.509 | 5.76 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

