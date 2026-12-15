# Kepler-1837

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158665571 | 2 | 2 min | 30,313 | 2460480 to 2460559 |
| Kepler | kplr009210387 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1837 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 226 | folded (SNR 12.2) | — | 0.01801 +0.00112 −0.00096 | 88.06 +1.27 −1.33 | 0.529 +0.201 −0.322 | 15.63 +2.09 −2.91 | 2.526 +0.138 −0.171 | 325 +41 −34 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 247 transits folded at one period: T0 2455696.91383 ± 0.00202, P 5.9061102 ± 0.0000284 d, 292 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1837 b folded, Kepler](figures/Kepler-1837_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1837 b subtracted; 30,134 points over 79.3179 d, white noise 40880 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.11. Listed: 26.67791 d (33630 ppm, SNR 8.357, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.67791 d | 33630 | 3.72 | 8.357 | 2 | threshold (single event: one transit carries 82% of the SNR²) |
| 22.09536 d | 31380 | 4.12 | 7.667 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 16.56856 d | 17310 | 3.96 | 6.387 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (6771 and 31548 ppm): an eclipsing binary at 33.1371 d?) |
| 11.68552 d | 13850 | 3.07 | 6.277 | 4 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (6215 and 21651 ppm): an eclipsing binary at 23.3710 d?) |
| 17.53317 d | 15120 | 3.24 | 6.264 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (5273 and 21295 ppm): an eclipsing binary at 35.0663 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1837 b subtracted; 64,547 points over 1459.45 d, white noise 710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.178149 d | 221.9 | 0.588 | 5.559 | 0 |  (0 transits with data) |
| 5.04249 d | 206.4 | 0.8 | 5.498 | 0 |  (0 transits with data) |
| 1.310325 d | 144.9 | 0.401 | 5.332 | 0 |  (0 transits with data) |
| 2.690526 d | 151.2 | 0.735 | 5.289 | 0 |  (0 transits with data) |
| 1.778545 d | 152.7 | 0.442 | 5.095 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

