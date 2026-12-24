# Kepler-611

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158113449 | 4 | 2 min | 64,284 | 2460313 to 2460559 |
| Kepler | kplr009076513 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-611 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 555 | folded (SNR 41.5) | — | 0.01416 +0.00035 −0.00031 | 84.34 +1.36 −1.10 | 0.494 +0.070 −0.098 | 5.02 +0.26 −0.23 | 3.321 +0.040 −0.047 | 201 +10 −9 | ok, 544 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 589 transits folded at one period: T0 2455693.41676 ± 0.0027, P 2.4370295 ± 0.0000156 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-611 b folded, Kepler](figures/Kepler-611_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-611 b subtracted; 63,948 points over 246.346 d, white noise 14930 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.25913 d | 17710 | 1.7 | 9.704 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (9872 and 26289 ppm): an eclipsing binary at 124.5183 d?) |
| 43.18604 d | 15800 | 1.44 | 9.541 | 3 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.2σ (9529 and 20742 ppm): an eclipsing binary at 86.3721 d?) |
| 32.97746 d | 12230 | 1.73 | 8.286 | 3 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (5599 and 26224 ppm): an eclipsing binary at 65.9549 d?) |
| 33.39525 d | 13530 | 1.72 | 7.785 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.9σ (3204 and 26239 ppm): an eclipsing binary at 66.7905 d?) |
| 21.50939 d | 9266 | 1.38 | 7.283 | 5 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-611 b subtracted; 64,569 points over 1459.45 d, white noise 247.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.614994 d | 44.19 | 0.84 | 4.644 | 0 |  (0 transits with data) |
| 0.6549227 d | 29.67 | 0.457 | 4.582 | 0 |  (0 transits with data) |
| 2.301036 d | 30.7 | 1.44 | 4.484 | 509 | alias |
| 1.652299 d | 27.29 | 1.17 | 4.274 | 304 | alias |
| 0.5529331 d | 20.95 | 0.602 | 4.065 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
