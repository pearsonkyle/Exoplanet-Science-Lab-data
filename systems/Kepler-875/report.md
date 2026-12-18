# Kepler-875

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273141643 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr007549209 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-875 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 23.2) | — | 0.02070 +0.00063 −0.00067 | 89.43 +0.30 −0.23 | 0.381 +0.129 −0.193 | 38.14 +2.07 −2.07 | 5.200 +0.137 −0.149 | 428 +26 −27 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455700.03802 ± 0.00432, P 27.5070714 ± 0.000282 d, 431 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-875 b folded, Kepler](figures/Kepler-875_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-875 b subtracted; 36,397 points over 52.654 d, white noise 44520 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.981444 d | 8649 | 4.49 | 7.039 | 52 | candidate |
| 9.817648 d | 25500 | 1.06 | 5.247 | 5 | candidate (single event: one transit carries 55% of the SNR²) |
| 3.896775 d | 15090 | 1.22 | 5.113 | 13 | candidate |
| 11.68759 d | 21050 | 1.83 | 4.82 | 5 | candidate |
| 2.938532 d | 9047 | 7.87 | 4.797 | 18 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-875 b subtracted; 64,567 points over 1459.45 d, white noise 367.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.386367 d | 146.4 | 0.673 | 5.623 | 0 |  (0 transits with data) |
| 5.693974 d | 123.6 | 0.712 | 5.563 | 0 |  (0 transits with data) |
| 6.429975 d | 114 | 0.919 | 5.466 | 0 |  (0 transits with data) |
| 23.34005 d | 178.3 | 1.36 | 5.38 | 46 | candidate |
| 4.730862 d | 99.5 | 0.831 | 5.222 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

