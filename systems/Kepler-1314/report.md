# Kepler-1314

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270955259 | 1 | 2 min | 19,611 | 2459391 to 2459419 |
| Kepler | kplr008892303 | 10 | 29 min | 37,457 | 2455372 to 2456424 |

## Kepler-1314 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | folded (SNR 65.1) | — | 0.08930 +0.00224 −0.00209 | 87.42 +0.12 −0.12 | 0.865 +0.012 −0.014 | 19.23 +0.65 −0.62 | 1.429 +0.036 −0.030 | 7974 +406 −368 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455899.78654 ± 0.00106, P 5.4247618 ± 0.000019 d, 5980 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1314 b folded, Kepler](figures/Kepler-1314_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1314 b subtracted; 19,567 points over 28.1616 d, white noise 87770 ppm; periods 0.5 to 14.081 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.349898 d | 43380 | 1.29 | 5.374 | 4 | candidate |
| 7.993775 d | 44190 | 1.5 | 5.165 | 3 | candidate |
| 3.191398 d | 44330 | 0.574 | 5.143 | 8 | candidate |
| 1.035313 d | 38200 | 0.226 | 5.012 | 26 | candidate |
| 1.932668 d | 32540 | 0.527 | 4.783 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1314 b subtracted; 37,344 points over 1051.49 d, white noise 1354 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.774163 d | 465.8 | 0.548 | 5.527 | 0 |  (0 transits with data) |
| 3.648015 d | 514.1 | 0.577 | 5.358 | 0 |  (0 transits with data) |
| 5.052482 d | 630.9 | 0.456 | 4.948 | 0 |  (0 transits with data) |
| 2.720808 d | 511.3 | 0.347 | 4.885 | 0 |  (0 transits with data) |
| 3.177339 d | 456.6 | 0.488 | 4.504 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

