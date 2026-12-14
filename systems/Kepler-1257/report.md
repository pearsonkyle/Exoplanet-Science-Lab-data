# Kepler-1257

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009229657 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1257 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 504 | folded (SNR 19.1) | — | 0.01440 +0.00050 −0.00044 | 88.68 +0.93 −1.29 | 0.192 +0.169 −0.134 | 8.28 +0.45 −0.43 | 2.424 +0.117 −0.107 | 207 +15 −13 | ok, 400 windows |

Kepler: too shallow to time transit by transit; all 539 transits folded at one period: T0 2455693.13716 ± 0.00195, P 2.6683178 ± 0.0000124 d, 215 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1257 b folded, Kepler](figures/Kepler-1257_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1257 b subtracted; 64,590 points over 1459.45 d, white noise 485.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.00799 d | 203.9 | 0.937 | 5.492 | 0 |  (0 transits with data) |
| 3.964612 d | 105.2 | 1.11 | 5.318 | 85 | alias |
| 7.20257 d | 114.1 | 1.56 | 5.123 | 178 | candidate |
| 1.833066 d | 96.11 | 0.502 | 4.871 | 0 |  (0 transits with data) |
| 0.8085216 d | 63.98 | 0.452 | 4.632 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

