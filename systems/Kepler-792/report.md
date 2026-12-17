# Kepler-792

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137401986 | 3 | 2 min | 53,608 | 2460313 to 2460559 |
| Kepler | kplr003749134 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-792 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 15.1) | — | 0.01637 +0.00054 −0.00056 | 87.19 +0.31 −0.30 | 0.745 +0.038 −0.048 | 15.18 +0.96 −0.84 | 3.897 +0.203 −0.094 | 268 +18 −18 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455691.19656 ± 0.00336, P 11.3012323 ± 0.0000902 d, 219 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-792 b folded, Kepler](figures/Kepler-792_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-792 b subtracted; 53,335 points over 246.345 d, white noise 27130 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5348913 d | 2949 | 2.87 | 7.412 | 142 | candidate |
| 1.067218 d | 2271 | 6.13 | 6.341 | 72 | alias |
| 1.604837 d | 4046 | 2.86 | 5.831 | 47 | candidate |
| 2.134368 d | 3203 | 5.49 | 5.711 | 36 | candidate |
| 3.753669 d | 3269 | 7.15 | 5.53 | 21 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-792 b subtracted; 64,600 points over 1459.45 d, white noise 386.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.361339 d | 127.1 | 0.633 | 5.827 | 0 |  (0 transits with data) |
| 7.796193 d | 129.9 | 0.985 | 5.507 | 2 | alias |
| 4.196613 d | 113.7 | 0.667 | 5.432 | 0 |  (0 transits with data) |
| 10.33415 d | 114.2 | 1.56 | 5.364 | 129 | candidate |
| 1.41612 d | 67.73 | 0.605 | 5.307 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

