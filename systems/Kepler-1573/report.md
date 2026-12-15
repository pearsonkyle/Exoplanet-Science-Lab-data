# Kepler-1573

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26752863 | 2 | 2 min | 33,279 | 2460507 to 2460559 |
| Kepler | kplr011509504 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1573 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 517 | folded (SNR 12.3) | — | 0.01024 +0.00047 −0.00051 | 84.83 +1.54 −1.20 | 0.545 +0.095 −0.143 | 6.02 +0.36 −0.32 | 2.836 +0.167 −0.144 | 105 +10 −10 | ok, 493 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 551 transits folded at one period: T0 2455694.77640 ± 0.00217, P 2.6157585 ± 0.0000135 d, 100 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1573 b folded, Kepler](figures/Kepler-1573_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1573 b subtracted; 33,117 points over 52.6541 d, white noise 23720 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.40211 d | 14150 | 1.12 | 5.559 | 3 | candidate |
| 2.002756 d | 4240 | 1.25 | 4.979 | 24 | candidate |
| 4.012758 d | 7121 | 0.848 | 4.818 | 12 | candidate |
| 1.680049 d | 4392 | 0.948 | 4.708 | 27 | candidate |
| 1.799191 d | 4707 | 0.867 | 4.652 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1573 b subtracted; 64,579 points over 1459.45 d, white noise 366.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.211856 d | 139.9 | 0.651 | 5.906 | 0 |  (0 transits with data) |
| 93.72112 d | 315.8 | 2.06 | 5.695 | 13 | candidate |
| 4.701871 d | 100.7 | 0.894 | 5.483 | 0 |  (0 transits with data) |
| 0.5020763 d | 33.54 | 0.624 | 4.675 | 0 |  (0 transits with data) |
| 2.350954 d | 55.96 | 1.03 | 4.639 | 54 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

