# Kepler-1348

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26582909 | 2 | 2 min | 33,300 | 2460507 to 2460559 |
| Kepler | kplr011662184 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1348 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.03) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 15.7) | — | 0.01626 +0.00056 −0.00063 | 88.65 +0.16 −0.15 | 0.704 +0.044 −0.053 | 29.76 +1.59 −1.57 | 5.193 +0.214 −0.199 | 264 +19 −20 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455695.27043 ± 0.00436, P 27.5722521 ± 0.000286 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1348 b folded, Kepler](figures/Kepler-1348_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1348 b subtracted; 33,133 points over 52.654 d, white noise 18370 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.189266 d | 5643 | 1.86 | 5.803 | 8 | candidate |
| 15.7122 d | 12410 | 1.06 | 5.699 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 12.37828 d | 6437 | 1.83 | 5.187 | 5 | alias |
| 0.5064769 d | 3796 | 0.299 | 5.166 | 91 | candidate |
| 0.6870693 d | 3165 | 0.554 | 4.997 | 66 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1348 b subtracted; 64,562 points over 1459.45 d, white noise 271.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.2455 d | 145.8 | 2.26 | 6.161 | 37 | candidate |
| 18.62185 d | 114.4 | 1.65 | 5.87 | 73 | alias |
| 9.415527 d | 106.1 | 0.984 | 5.746 | 0 |  (0 transits with data) |
| 3.843202 d | 77.11 | 0.673 | 5.493 | 0 |  (0 transits with data) |
| 23.98802 d | 121.7 | 1.59 | 5.475 | 57 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

