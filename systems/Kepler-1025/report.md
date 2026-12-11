# Kepler-1025

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164727439 | 8 | 30 min, 10 min, 2 min | 65,732 | 2458683 to 2460533 |
| Kepler | kplr008081187 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1025 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 28.4) | — | 0.01407 +0.00037 −0.00034 | 89.58 +0.28 −0.35 | 0.290 +0.195 −0.193 | 39.83 +1.68 −3.24 | 6.932 +0.123 −0.119 | 198 +10 −9 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455694.97036 ± 0.00609, P 37.3228802 ± 0.000536 d, 193 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1025 b folded, Kepler](figures/Kepler-1025_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1025 b subtracted; 65,388 points over 1849.77 d, white noise 5998 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.93507 d | 6684 | 3.98 | 9.189 | 3 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 7.2σ; another planet's transit or a gap's edge?)) |
| 71.55094 d | 6782 | 4.32 | 9.118 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 15, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.6σ (16481 and 2606 ppm): an eclipsing binary at 143.1019 d?) |
| 89.43867 d | 6771 | 4.32 | 9.103 | 3 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 7.0σ; another planet's transit or a gap's edge?)) |
| 72.95264 d | 4817 | 5.09 | 8.684 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 7.6σ; another planet's transit or a gap's edge?)) |
| 92.57583 d | 7083 | 3.35 | 8.656 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 6.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1025 b subtracted; 65,009 points over 1470.42 d, white noise 140.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.60897 d | 80.74 | 0.903 | 6.116 | 0 |  (0 transits with data) |
| 88.93931 d | 109.2 | 2.42 | 6.071 | 16 | candidate |
| 2.647112 d | 32.21 | 0.85 | 6.058 | 0 |  (0 transits with data) |
| 10.83211 d | 48.55 | 1.31 | 5.563 | 80 | candidate |
| 4.596259 d | 35.28 | 0.979 | 5.386 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

