# Kepler-294

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158487005 | 2 | 2 min | 29,755 | 2460480 to 2460559 |
| Kepler | kplr009455556 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-294 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 355 | folded (SNR 16.1) | — | 0.01574 +0.00058 −0.00054 | 88.88 +0.77 −0.95 | 0.214 +0.165 −0.143 | 10.86 +0.43 −0.44 | 2.571 +0.082 −0.111 | 248 +19 −17 | ok, 330 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 380 transits folded at one period: T0 2455712.80513 ± 0.00209, P 3.7012342 ± 0.0000189 d, 262 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-294 b folded, Kepler](figures/Kepler-294_b_kepler_fold.svg)

## Kepler-294 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 195 | folded (SNR 34.9) | — | 0.02512 +0.00055 −0.00051 | 89.44 +0.39 −0.50 | 0.153 +0.129 −0.105 | 15.45 +0.44 −0.43 | 3.304 +0.068 −0.080 | 631 +28 −26 | ok, 193 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 214 transits folded at one period: T0 2455712.76267 ± 0.00269, P 6.6264366 ± 0.0000434 d, 675 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-294 c folded, Kepler](figures/Kepler-294_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-294 b, Kepler-294 c subtracted; 29,592 points over 79.3179 d, white noise 48810 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.99681 d | 24720 | 3.65 | 6.87 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 19.60912 d | 21450 | 2.95 | 6.473 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.135149 d | 9736 | 0.879 | 5.707 | 38 | candidate |
| 4.373281 d | 12300 | 1.97 | 5.662 | 10 | candidate (single event: one transit carries 55% of the SNR²) |
| 2.805341 d | 5933 | 4.61 | 5.58 | 17 | candidate (one transit deviates (epoch 2, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-294 b, Kepler-294 c subtracted; 62,958 points over 1421.2 d, white noise 567.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.04979 d | 471 | 1.43 | 6.056 | 18 | candidate |
| 3.857662 d | 160.7 | 0.803 | 5.759 | 0 |  (0 transits with data) |
| 2.450819 d | 147.2 | 0.57 | 5.555 | 0 |  (0 transits with data) |
| 1.772869 d | 133.9 | 0.453 | 5.285 | 0 |  (0 transits with data) |
| 2.767629 d | 126.5 | 0.734 | 5.131 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

