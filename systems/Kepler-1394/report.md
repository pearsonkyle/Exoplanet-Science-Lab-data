# Kepler-1394

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164527695 | 10 | 30 min, 2 min | 156,129 | 2458683 to 2460559 |
| Kepler | kplr008801316 | 21 | 29 min, 59 s | 346,838 | 2454954 to 2456424 |

## Kepler-1394 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 306 | folded (SNR 11.5) | — | 0.00494 +0.00023 −0.00030 | 88.41 +1.13 −1.42 | 0.171 +0.152 −0.122 | 6.18 +0.23 −0.22 | 4.810 +0.189 −0.228 | 24 +2 −3 | ok, 153 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 324 transits folded at one period: T0 2455688.87846 ± 0.00421, P 3.9376925 ± 0.0000391 d, 23 ppm in the fold.

Kepler fit: 153 of 305 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the amplitude is not measured: K < 1019 m/s, mass < 11.26 M Jup (95%), e held.

![Kepler-1394 b folded, Kepler](figures/Kepler-1394_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1394 b subtracted; 155,569 points over 1875.82 d, white noise 2186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.43488 d | 1499 | 4.68 | 8.54 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 83.05581 d | 1121 | 3.61 | 7.568 | 3 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 8, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ (1936 and 855 ppm): an eclipsing binary at 166.1116 d?) |
| 90.96061 d | 972.4 | 5.55 | 7.495 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 19, 3.0σ; another planet's transit or a gap's edge?)) |
| 72.76708 d | 1030 | 3.1 | 7.206 | 4 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 24, 3.1σ; another planet's transit or a gap's edge?)) |
| 84.392 d | 985.4 | 4.34 | 7.206 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1394 b subtracted; 345,563 points over 1470.43 d, white noise 65.83 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.77197 d | 191.6 | 0.931 | 9.781 | 4 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 18, 18.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.4σ (72 and 276 ppm): an eclipsing binary at 157.5439 d?) |
| 21.74184 d | 33.66 | 3.24 | 6.365 | 57 | alias |
| 3.435165 d | 19.27 | 1.08 | 5.779 | 116 | candidate (one transit deviates (epoch 428, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 1.032436 d | 7.019 | 2.89 | 5.694 | 1150 | alias |
| 1.717582 d | 12.31 | 1.31 | 5.667 | 491 | candidate (one transit deviates (epoch 856, 13.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

