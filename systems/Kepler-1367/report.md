# Kepler-1367

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158731868 | 3 | 2 min | 45,792 | 2460480 to 2460559 |
| Kepler | kplr010591855 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 851 | folded (SNR 15.7) | — | 0.01336 +0.00068 −0.00061 | 87.06 +1.73 −1.24 | 0.376 +0.149 −0.221 | 7.34 +0.30 −0.29 | 1.540 +0.081 −0.093 | 178 +18 −16 | ok, 848 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 910 transits folded at one period: T0 2455693.66389 ± 0.00117, P 1.5740936 ± 0.00000437 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1367 b folded, Kepler](figures/Kepler-1367_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1367 b subtracted; 45,536 points over 79.318 d, white noise 24670 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.19554 d | 29020 | 3.39 | 8.189 | 1 |  (1 transit with data) |
| 19.75935 d | 13980 | 1.59 | 6.761 | 4 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?)) |
| 23.6875 d | 16450 | 1.58 | 6.598 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (10082 and 37690 ppm): an eclipsing binary at 47.3750 d?) |
| 8.932492 d | 8253 | 2.22 | 6.398 | 8 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |
| 6.37687 d | 9262 | 1.19 | 5.944 | 10 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1367 b subtracted; 64,588 points over 1459.45 d, white noise 500.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.393432 d | 95.16 | 0.562 | 5.456 | 0 |  (0 transits with data) |
| 1.162348 d | 111.2 | 0.338 | 5.444 | 0 |  (0 transits with data) |
| 2.786873 d | 130.4 | 0.582 | 5.391 | 0 |  (0 transits with data) |
| 2.554482 d | 84.57 | 1.27 | 5.26 | 297 | candidate |
| 0.9822494 d | 92.52 | 0.297 | 4.624 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
