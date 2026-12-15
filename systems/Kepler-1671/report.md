# Kepler-1671

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137337090 | 8 | 30 min, 10 min, 2 min | 70,484 | 2458683 to 2460559 |
| Kepler | kplr004365645 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-1671 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 327 | folded (SNR 27.1) | — | 0.01159 +0.00050 −0.00050 | 87.85 +0.82 −0.62 | 0.468 +0.106 −0.172 | 12.35 +0.64 −0.67 | 2.298 +0.131 −0.077 | 134 +12 −11 | ok, 167 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 349 transits folded at one period: T0 2455689.32403 ± 0.00202, P 4.1678730 ± 0.0000198 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1671 b folded, Kepler](figures/Kepler-1671_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1671 b subtracted; 70,136 points over 1875.84 d, white noise 4471 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 21.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.86403 d | 187800 | 2.64 | 56.74 | 1 | threshold (1 transit with data) |
| 81.65167 d | 17420 | 7.23 | 25.61 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 31.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.4σ; odd/even depths differ by 36.6σ (3473 and 61630 ppm): an eclipsing binary at 163.3033 d?) |
| 56.53912 d | 29470 | 2.43 | 22.78 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.4σ; odd/even depths differ by 28.1σ (6389 and 86699 ppm): an eclipsing binary at 113.0782 d?) |
| 98.85892 d | 33370 | 1.88 | 22.74 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.8σ; odd/even depths differ by 27.9σ (7057 and 96751 ppm): an eclipsing binary at 197.7178 d?) |
| 89.40395 d | 24560 | 1.84 | 20.85 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 48.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1671 b subtracted; 65,055 points over 1470.42 d, white noise 129.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.63963 d | 109.1 | 5.82 | 8.333 | 14 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.0σ (53 and 161 ppm): an eclipsing binary at 195.2793 d?) |
| 80.32591 d | 64.79 | 9.02 | 7.168 | 16 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 12, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (27 and 118 ppm): an eclipsing binary at 160.6518 d?) |
| 42.22709 d | 123.7 | 1.82 | 7.13 | 32 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 23, 10.6σ; another planet's transit or a gap's edge?)) |
| 17.2747 d | 73 | 1.95 | 6.694 | 79 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 58, 11.2σ; another planet's transit or a gap's edge?)) |
| 65.09142 d | 94.01 | 3.97 | 6.395 | 21 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

