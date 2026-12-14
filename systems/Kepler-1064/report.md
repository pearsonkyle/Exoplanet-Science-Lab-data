# Kepler-1064

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137315852 | 7 | 30 min, 10 min, 2 min | 52,103 | 2458683 to 2460367 |
| Kepler | kplr002304320 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1064 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 28.9) | — | 0.01926 +0.00041 −0.00047 | 88.64 +0.07 −0.08 | 0.777 +0.022 −0.025 | 32.75 +0.95 −1.00 | 2.541 +0.098 −0.067 | 371 +16 −18 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455694.74805 ± 0.00215, P 16.5408158 ± 0.0000844 d, 308 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1064 b folded, Kepler](figures/Kepler-1064_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1064 b subtracted; 51,816 points over 1684.07 d, white noise 6199 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 28.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.07257 d | 77070 | 1.73 | 40.98 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 47.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.2σ; odd/even depths differ by 56.3σ (7680 and 238967 ppm): an eclipsing binary at 166.1451 d?) |
| 67.49646 d | 73400 | 1.88 | 40.43 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 47.3σ; another planet's transit or a gap's edge?)) |
| 81.5982 d | 71690 | 1.9 | 40.23 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 47.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.6σ; odd/even depths differ by 56.4σ (8632 and 231488 ppm): an eclipsing binary at 163.1964 d?) |
| 80.15161 d | 70490 | 1.88 | 39.92 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 48.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.9σ; odd/even depths differ by 56.9σ (7970 and 232275 ppm): an eclipsing binary at 160.3032 d?) |
| 98.56341 d | 59540 | 1.88 | 35.99 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 51.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.2σ; odd/even depths differ by 60.7σ (3458 and 232266 ppm): an eclipsing binary at 197.1268 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1064 b subtracted; 64,554 points over 1459.45 d, white noise 188.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.975085 d | 41.06 | 2.75 | 6.824 | 223 | candidate |
| 98.05854 d | 156.7 | 1.9 | 5.617 | 15 | candidate |
| 11.26133 d | 89.25 | 0.71 | 5.5 | 0 |  (0 transits with data) |
| 11.95007 d | 52.71 | 2.13 | 5.398 | 109 | alias |
| 5.552287 d | 51.17 | 0.974 | 5.268 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

