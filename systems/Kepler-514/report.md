# Kepler-514

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405717552 | 13 | 30 min, 2 min | 163,877 | 2458683 to 2460559 |
| Kepler | kplr011905011 | 28 | 29 min, 59 s | 939,167 | 2454954 to 2456424 |

## Kepler-514 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 4.81) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 35.5) | — | 0.01138 +0.00042 −0.00044 | 85.67 +1.10 −0.95 | 0.759 +0.061 −0.103 | 10.04 +1.54 −1.14 | 2.877 +0.089 −0.065 | 129 +10 −10 | ok, not converged, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455689.14724 ± 0.00254, P 5.6517947 ± 0.0000339 d, 118 ppm in the fold.

Kepler fit: 87 of 173 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-514 b folded, Kepler](figures/Kepler-514_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-514 b subtracted; 163,004 points over 1875.82 d, white noise 2638 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.76144 d | 1676 | 4.77 | 8.162 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 61.8741 d | 1122 | 5.66 | 8.067 | 5 | alias (single event: one transit carries 54% of the SNR²) |
| 92.81139 d | 1162 | 5.6 | 7.988 | 4 | alias (single event: one transit carries 55% of the SNR²) |
| 91.60123 d | 1211 | 5.66 | 7.841 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 74.24424 d | 1148 | 5.67 | 7.738 | 3 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-514 b subtracted; 936,400 points over 1470.42 d, white noise 381.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31705 d | 40.91 | 3.94 | 6.645 | 37 | candidate |
| 67.20517 d | 63.23 | 3.55 | 6.098 | 14 | alias (one transit deviates (epoch 17, 4.2σ; another planet's transit or a gap's edge?)) |
| 99.06454 d | 90.08 | 2.54 | 5.996 | 9 | candidate |
| 64.97966 d | 52.13 | 4.51 | 5.957 | 16 | candidate |
| 2.545369 d | 18.42 | 1.06 | 5.423 | 269 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

