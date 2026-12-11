# K2-259

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377259959 | 2 | 2 min | 26,355 | 2459553 to 2460799 |
| K2 | ktwo229131722 | 1 | 29 min | 2,403 | 2457583 to 2457652 |

## K2-259 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.84) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 7.65) | — | 0.01397 +0.00111 −0.00117 | 89.06 +0.52 −0.34 | 0.401 +0.136 −0.218 | 24.22 +0.56 −0.55 | 4.530 +0.301 −0.308 | 195 +32 −31 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.84; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2457616.67011 ± 0.00613, P 15.4811726 ± 0.00476 d, 255 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-259 b folded, K2](figures/K2-259_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-259 b subtracted; 26,222 points over 1245.48 d, white noise 3565 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 5.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.65956 d | 3810 | 5.16 | 10.8 | 1 |  (1 transit with data) |
| 13.10466 d | 2754 | 4.4 | 10.29 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (3846 and 1535 ppm): an eclipsing binary at 26.2093 d?) |
| 12.83446 d | 2754 | 4.4 | 10.29 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (3847 and 1535 ppm): an eclipsing binary at 25.6689 d?) |
| 13.53198 d | 2753 | 4.4 | 10.28 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |
| 12.96815 d | 2753 | 4.4 | 10.28 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-259 b subtracted; 2,339 points over 69.0389 d, white noise 99.36 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.361864 d | 108.5 | 0.862 | 6.435 | 0 |  (0 transits with data) |
| 15.19093 d | 195.4 | 3.52 | 5.694 | 3 | residue (single event: one transit carries 52% of the SNR²) |
| 10.41324 d | 150.5 | 3.11 | 5.59 | 6 | alias |
| 6.734323 d | 174.1 | 1.66 | 5.562 | 5 | candidate |
| 8.226076 d | 228 | 0.913 | 5.493 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

