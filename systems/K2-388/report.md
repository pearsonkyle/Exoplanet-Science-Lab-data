# K2-388

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49735922 | 5 | 30 min, 10 min, 2 min | 42,461 | 2458354 to 2460828 |
| K2 | ktwo245943455 | 1 | 29 min | 3,037 | 2457739 to 2457817 |

## K2-388 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | folded (SNR 11.1) | — | 0.03575 +0.00180 −0.00174 | 89.08 +0.60 −0.59 | 0.248 +0.146 −0.160 | 15.44 +0.58 −0.59 | 3.135 +0.107 −0.119 | 1278 +132 −121 | ok, 14 windows |
| K2 | 9 | folded (SNR 11) | — | 0.03215 +0.00214 −0.00225 | 88.42 +0.93 −0.59 | 0.431 +0.142 −0.250 | 15.56 +0.73 −0.69 | 2.906 +0.224 −0.206 | 1033 +142 −140 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2459592.87010 ± 0.00298, P 6.3392747 ± 0.0000265 d, 1260 ppm in the fold.

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2457779.82458 ± 0.00253, P 6.3401174 ± 0.00071 d, 1340 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-388 b folded, TESS](figures/K2-388_b_tess_fold.svg)

![K2-388 b folded, K2](figures/K2-388_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-388 b subtracted; 42,232 points over 2474.01 d, white noise 3364 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 6.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.22898 d | 3670 | 1.98 | 9.929 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 3.1σ; another planet's transit or a gap's edge?)) |
| 57.48642 d | 3660 | 1.99 | 9.59 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 13, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (5398 and 2018 ppm): an eclipsing binary at 114.9728 d?) |
| 43.9602 d | 3659 | 1.98 | 9.585 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 17, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (5403 and 2017 ppm): an eclipsing binary at 87.9204 d?) |
| 49.82156 d | 3659 | 1.98 | 9.585 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 15, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (5403 and 2020 ppm): an eclipsing binary at 99.6431 d?) |
| 40.1534 d | 3434 | 1.98 | 9.542 | 3 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 18, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 4.1σ (2246 and 5282 ppm): an eclipsing binary at 80.3068 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-388 b subtracted; 2,915 points over 78.1513 d, white noise 326.8 ppm; periods 0.5 to 39.076 d; the periodogram's noise floor is SNR 20.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.40918 d | 73930 | 3.28 | 153.1 | 1 | untested (1 transit with data; odd/even depths differ by 89.9σ (172 and 75880 ppm): an eclipsing binary at 70.8184 d?) |
| 25.57516 d | 74950 | 2.95 | 149.3 | 1 | alias (1 transit with data) |
| 38.33456 d | 60160 | 4.13 | 140.1 | 1 | untested (1 transit with data; odd/even depths differ by 89.7σ (1035 and 63320 ppm): an eclipsing binary at 76.6691 d?) |
| 33.69575 d | 81990 | 2.34 | 139.7 | 1 | alias (1 transit with data) |
| 27.93452 d | 82420 | 1.8 | 131.6 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

