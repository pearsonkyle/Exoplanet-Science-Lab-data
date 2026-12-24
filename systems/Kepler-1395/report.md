# Kepler-1395

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63204326 | 10 | 30 min, 10 min, 2 min | 85,042 | 2458683 to 2460559 |
| Kepler | kplr010471515 | 18 | 29 min | 65,283 | 2454954 to 2456424 |

## Kepler-1395 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 356 | folded (SNR 11.7) | — | 0.00521 +0.00022 −0.00023 | 88.62 +0.93 −1.08 | 0.215 +0.168 −0.143 | 8.96 +0.30 −0.27 | 3.141 +0.123 −0.137 | 27 +2 −2 | ok, 350 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 385 transits folded at one period: T0 2455689.39908 ± 0.00249, P 3.7847742 ± 0.0000222 d, 27 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the amplitude is not measured: K < 960 m/s, mass < 8.215 M Jup (95%), e held.

![Kepler-1395 b folded, Kepler](figures/Kepler-1395_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1395 b subtracted; 84,588 points over 1875.84 d, white noise 2427 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.92029 d | 89530 | 0.356 | 59.4 | 1 | alias (1 transit with data) |
| 94.3605 d | 89190 | 0.356 | 59.27 | 1 | threshold (1 transit with data) |
| 95.42523 d | 76300 | 0.323 | 50.91 | 0 | undersampled (0 transits with data) |
| 66.52112 d | 59720 | 0.356 | 43.79 | 1 | alias (1 transit with data; odd/even depths differ by 49.6σ (135723 and 7016 ppm): an eclipsing binary at 133.0422 d?) |
| 81.23665 d | 44570 | 0.323 | 38.48 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1395 b subtracted; 65,065 points over 1470.42 d, white noise 81.61 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.95636 d | 77.76 | 2.84 | 6.893 | 15 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 12, 6.1σ; another planet's transit or a gap's edge?)) |
| 59.64405 d | 40.11 | 6 | 6.54 | 24 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 19, 7.9σ; another planet's transit or a gap's edge?)) |
| 2.574861 d | 19.69 | 0.79 | 5.704 | 0 |  (0 transits with data) |
| 2.70948 d | 16.6 | 1.16 | 5.628 | 187 | candidate |
| 2.895321 d | 20.42 | 0.755 | 5.432 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
