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

**TESS:** Kepler-1043 b subtracted; 62,655 points over 246.346 d, white noise 20030 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 6.98. Listed: 46.1792 d (42710 ppm, SNR 17.17, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.1792 d | 42710 | 1.56 | 17.17 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 5, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 7.9σ (23326 and 62869 ppm): an eclipsing binary at 92.3584 d?) |
| 31.98154 d | 35090 | 1.51 | 13.85 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 11.2σ (6834 and 63388 ppm): an eclipsing binary at 63.9631 d?) |
| 50.03262 d | 32220 | 1.52 | 13.66 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 8.7σ; another planet's transit or a gap's edge?)) |
| 31.53187 d | 33160 | 1.5 | 13.1 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, -8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.0σ; odd/even depths differ by 12.0σ (2724 and 63511 ppm): an eclipsing binary at 63.0637 d?) |
| 35.81928 d | 29840 | 1.51 | 13.09 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 9.4σ; another planet's transit or a gap's edge?)) |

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

