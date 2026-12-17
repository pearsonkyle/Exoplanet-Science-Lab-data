# Kepler-612

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009279669 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-612 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 358 | folded (SNR 65.1) | — | 0.03128 +0.00257 −0.00207 | 82.06 +0.52 −0.52 | 0.933 +0.015 −0.019 | 6.76 +0.35 −0.36 | 1.881 +0.127 −0.123 | 978 +168 −125 | ok, 13 windows |

Kepler: too shallow to time transit by transit; all 387 transits folded at one period: T0 2455693.16024 ± 0.00173, P 3.7221661 ± 0.0000153 d, 649 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-612 b folded, Kepler](figures/Kepler-612_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-612 b subtracted; 64,566 points over 1459.45 d, white noise 328.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.8258 d | 203.9 | 1.66 | 6.035 | 37 | candidate |
| 10.57217 d | 112.4 | 1.51 | 5.909 | 122 | candidate |
| 2.115406 d | 78.69 | 0.479 | 5.198 | 0 |  (0 transits with data) |
| 3.271339 d | 62.1 | 1.12 | 5.05 | 115 | candidate |
| 2.038047 d | 62.03 | 0.677 | 4.942 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

