# Kepler-1796

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008591693 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1796 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 45 | folded (SNR 22.6) | — | 0.02337 +0.00069 −0.00068 | 88.87 +0.10 −0.11 | 0.802 +0.027 −0.031 | 40.50 +2.49 −2.39 | 3.538 +0.080 −0.073 | 546 +33 −31 | ok, 44 windows |

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455694.10832 ± 0.003, P 29.4557849 ± 0.000209 d, 439 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1796 b folded, Kepler](figures/Kepler-1796_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1796 b subtracted; 64,582 points over 1459.45 d, white noise 306.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.76285 d | 149.4 | 0.99 | 5.748 | 1 |  (1 transit with data) |
| 12.2659 d | 122.8 | 0.989 | 5.354 | 3 | candidate |
| 16.28313 d | 129 | 1.18 | 5.348 | 33 | candidate |
| 19.00358 d | 132 | 1.24 | 5.128 | 36 | candidate |
| 1.857215 d | 52.13 | 0.763 | 5.127 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

