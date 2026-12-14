# Kepler-1196

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63210324 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr008099138 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1196 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 17.2) | — | 0.02256 +0.00097 −0.00096 | 89.38 +0.16 −0.12 | 0.767 +0.059 −0.103 | 70.88 +10.92 −7.36 | 4.811 +0.137 −0.141 | 509 +45 −43 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455702.64999 ± 0.00405, P 66.1846116 ± 0.000636 d, 434 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1196 b folded, Kepler](figures/Kepler-1196_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1196 b subtracted; 36,400 points over 52.6538 d, white noise 25400 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.315907 d | 9866 | 0.541 | 5.826 | 21 | candidate |
| 3.087443 d | 7750 | 1.02 | 5.476 | 16 | candidate |
| 0.7716475 d | 3785 | 1.06 | 5.446 | 64 | candidate |
| 1.545639 d | 3561 | 2.24 | 5.283 | 33 | candidate |
| 3.46868 d | 15960 | 0.262 | 5.281 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1196 b subtracted; 64,569 points over 1459.45 d, white noise 304 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.794498 d | 76.69 | 2.07 | 5.903 | 168 | candidate |
| 8.179297 d | 154.3 | 0.518 | 5.88 | 0 |  (0 transits with data) |
| 54.23301 d | 132.5 | 4.87 | 5.606 | 22 | candidate |
| 19.62184 d | 97.4 | 2.82 | 5.486 | 67 | candidate |
| 5.434726 d | 74.79 | 1.23 | 5.311 | 119 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

