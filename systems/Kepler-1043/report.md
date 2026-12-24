# Kepler-1043

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123358827 | 4 | 2 min | 63,020 | 2460313 to 2460559 |
| Kepler | kplr010384798 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1043 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 24) | — | 0.02148 +0.00054 −0.00055 | 89.70 +0.20 −0.22 | 0.272 +0.168 −0.174 | 50.77 +2.35 −3.12 | 5.638 +0.163 −0.087 | 461 +24 −23 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455684.39934 ± 0.00493, P 38.5052616 ± 0.00045 d, 448 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1043 b folded, Kepler](figures/Kepler-1043_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1043 b subtracted; 62,667 points over 246.346 d, white noise 20030 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.1792 d | 42700 | 1.56 | 17.31 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.0σ (23316 and 62868 ppm): an eclipsing binary at 92.3584 d?) |
| 29.40267 d | 36110 | 1.53 | 14.5 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 7.7σ; another planet's transit or a gap's edge?)) |
| 31.98158 d | 34560 | 1.57 | 14.02 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 11.4σ (6788 and 62790 ppm): an eclipsing binary at 63.9632 d?) |
| 49.83869 d | 30280 | 1.69 | 13.87 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 8.7σ; another planet's transit or a gap's edge?)) |
| 36.50648 d | 31960 | 1.51 | 13.43 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.1σ; odd/even depths differ by 12.0σ (5800 and 63337 ppm): an eclipsing binary at 73.0130 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1043 b subtracted; 64,579 points over 1459.45 d, white noise 340.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.43475 d | 172.3 | 1.13 | 5.759 | 19 | alias |
| 28.31056 d | 178.1 | 1.39 | 5.319 | 37 | candidate |
| 3.732317 d | 74.18 | 1.03 | 5.278 | 31 | candidate |
| 2.943627 d | 67.55 | 0.947 | 5.169 | 0 |  (0 transits with data) |
| 5.921767 d | 103.7 | 0.794 | 5.142 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
