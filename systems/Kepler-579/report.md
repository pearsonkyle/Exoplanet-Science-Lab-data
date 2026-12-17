# Kepler-579

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138959504 | 4 | 2 min | 74,712 | 2459391 to 2459824 |
| Kepler | kplr004847534 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-579 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 32.8) | — | 0.01915 +0.00044 −0.00046 | 88.50 +0.16 −0.15 | 0.650 +0.037 −0.050 | 24.85 +1.03 −1.03 | 2.327 +0.062 −0.035 | 367 +17 −17 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 124 transits folded at one period: T0 2455694.00249 ± 0.00206, P 9.6685371 ± 0.0000472 d, 353 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-579 b folded, Kepler](figures/Kepler-579_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-579 b subtracted; 74,520 points over 433.571 d, white noise 24700 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.54. Listed: 67.1415 d (32610 ppm, SNR 11.69, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.1415 d | 32610 | 2.19 | 11.69 | 2 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 6, -3.8σ; another planet's transit or a gap's edge?)) |
| 57.54986 d | 32610 | 2.19 | 11.69 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 7, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (16328 and 44022 ppm): an eclipsing binary at 115.0997 d?) |
| 64.88223 d | 32350 | 2.19 | 11.38 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, -4.1σ; another planet's transit or a gap's edge?)) |
| 68.98656 d | 25430 | 2.6 | 10.94 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 6, -4.4σ; another planet's transit or a gap's edge?)) |
| 71.34331 d | 25770 | 2.59 | 10.9 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, -4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-579 b subtracted; 51,630 points over 1459.45 d, white noise 219.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.32932 d | 193.4 | 1.47 | 6.425 | 21 | candidate |
| 9.182188 d | 101.6 | 0.916 | 5.995 | 0 |  (0 transits with data) |
| 7.993653 d | 94.01 | 0.806 | 5.701 | 0 |  (0 transits with data) |
| 7.350364 d | 94.28 | 0.711 | 5.548 | 0 |  (0 transits with data) |
| 2.43804 d | 69.23 | 0.412 | 5.321 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

