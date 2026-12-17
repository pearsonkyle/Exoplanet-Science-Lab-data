# Kepler-793

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139036121 | 4 | 2 min | 73,016 | 2460313 to 2460559 |
| Kepler | kplr003660924 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-793 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |
| Kepler | 250 | folded (SNR 15) | — | 0.01263 +0.00053 −0.00051 | 88.42 +1.06 −1.27 | 0.287 +0.191 −0.191 | 10.28 +0.87 −0.83 | 2.976 +0.266 −0.135 | 159 +14 −13 | ok, 249 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 275 transits folded at one period: T0 2455695.99743 ± 0.00243, P 4.2415540 ± 0.0000245 d, 155 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-793 b folded, Kepler](figures/Kepler-793_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-793 b subtracted; 72,693 points over 246.345 d, white noise 23610 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.48678 d | 12670 | 0.806 | 6.865 | 9 | candidate |
| 1.085589 d | 4055 | 0.458 | 5.321 | 94 | candidate |
| 1.513489 d | 4223 | 0.567 | 5.275 | 69 | candidate |
| 0.6064186 d | 3499 | 0.324 | 5.135 | 166 | candidate |
| 1.466689 d | 4004 | 0.549 | 5.001 | 71 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-793 b subtracted; 51,657 points over 1459.45 d, white noise 352.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.845448 d | 74.32 | 1.21 | 7.222 | 272 | threshold |
| 34.03352 d | 237.3 | 1.56 | 6.066 | 31 | candidate |
| 1.189996 d | 69.95 | 0.515 | 5.505 | 0 |  (0 transits with data) |
| 1.763082 d | 78.88 | 0.585 | 5.451 | 0 |  (0 transits with data) |
| 3.69076 d | 64.44 | 1.83 | 5.406 | 282 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

