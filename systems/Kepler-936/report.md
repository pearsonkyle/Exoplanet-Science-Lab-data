# Kepler-936

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009895006 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-936 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 128 | folded (SNR 18.1) | — | 0.01400 +0.00075 −0.00070 | 88.53 +0.56 −0.43 | 0.583 +0.111 −0.189 | 22.69 +2.31 −2.01 | 2.942 +0.165 −0.154 | 196 +21 −19 | ok, 126 windows |

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455695.50044 ± 0.00226, P 10.5614112 ± 0.0000567 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-936 b folded, Kepler](figures/Kepler-936_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-936 b subtracted; 64,574 points over 1459.45 d, white noise 244.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.961624 d | 81.86 | 1.16 | 5.607 | 51 | candidate |
| 45.26135 d | 156.3 | 1.75 | 5.598 | 27 | candidate |
| 7.124153 d | 94.89 | 0.679 | 5.567 | 0 |  (0 transits with data) |
| 2.395661 d | 57.83 | 0.556 | 5.246 | 0 |  (0 transits with data) |
| 3.038445 d | 44.86 | 1.11 | 5.158 | 109 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

