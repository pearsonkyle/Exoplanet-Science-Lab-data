# Kepler-1412

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424815791 | 10 | 30 min, 10 min, 3 min, 2 min | 92,740 | 2458683 to 2460559 |
| Kepler | kplr011403530 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1412 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 375 | folded (SNR 13.6) | — | 0.00623 +0.00026 −0.00026 | 85.17 +0.92 −0.70 | 0.566 +0.065 −0.089 | 6.73 +0.29 −0.26 | 3.443 +0.142 −0.144 | 39 +3 −3 | ok, 369 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 402 transits folded at one period: T0 2455689.01349 ± 0.00283, P 3.6146357 ± 0.0000241 d, 36.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1412 b folded, Kepler](figures/Kepler-1412_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1412 b subtracted; 92,177 points over 1875.84 d, white noise 4432 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.39185 d | 339400 | 0.394 | 109.3 | 0 | residue (0 transits with data) |
| 90.88868 d | 294000 | 0.394 | 100 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, -48.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.2σ; odd/even depths differ by 59.1σ (383563 and 17203 ppm): an eclipsing binary at 181.7774 d?) |
| 83.72904 d | 206100 | 0.394 | 86.14 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -53.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 69.9σ; odd/even depths differ by 71.3σ (10955 and 348849 ppm): an eclipsing binary at 167.4581 d?) |
| 69.10289 d | 198300 | 0.394 | 83.68 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, -55.1σ; another planet's transit or a gap's edge?)) |
| 89.47221 d | 163000 | 0.394 | 75.69 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1412 b subtracted; 65,048 points over 1470.42 d, white noise 116.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.29477 d | 108.8 | 3.29 | 8.099 | 14 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 10, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (61 and 154 ppm): an eclipsing binary at 186.5895 d?) |
| 69.23328 d | 80.86 | 4.64 | 7.865 | 17 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 14, 13.6σ; another planet's transit or a gap's edge?)) |
| 67.37209 d | 97.37 | 2.83 | 7.446 | 18 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 15, 13.9σ; another planet's transit or a gap's edge?)) |
| 89.85863 d | 89.52 | 3.98 | 7.358 | 15 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 14.5σ; another planet's transit or a gap's edge?)) |
| 64.12186 d | 85.27 | 3.28 | 7.255 | 19 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (134 and 43 ppm): an eclipsing binary at 128.2437 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

