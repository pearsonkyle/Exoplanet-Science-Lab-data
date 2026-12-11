# HD 73344

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175193677 | 5 | 2 min, 3 min | 63,719 | 2459526 to 2461063 |
| K2 | ktwo212178066 | 2 | 29 min, 59 s | 70,477 | 2458095 to 2458302 |

## HD 73344 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 2.95 | 0.02208 +0.00041 −0.00042 | 87.97 +0.10 −0.11 | 0.801 +0.016 −0.017 | 22.95 +0.77 −0.77 | 3.257 +0.043 −0.040 | 488 +18 −18 | ok, 7 windows |
| K2 | 9 | folded (SNR 7.38) | — | 0.04484 +0.00074 −0.00149 | 87.70 +0.10 −0.09 | 0.922 +0.013 −0.017 | 22.99 +0.76 −0.71 | 2.539 +0.147 −0.133 | 2011 +67 −132 | ok, 8 windows |

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2458205.01352 ± 0.00297, P 15.5720427 ± 0.000775 d, 876 ppm in the fold.

**All missions on one line:** 7 times over 4.2 yr; T0 2460031.662327 ± 0.000669, P 15.61097814 ± 2.1e-5 d; χ²ᵣ 0.3101, scatter 1.27 min (median error 2.95 min). No flag.

![O − C of HD 73344 b](figures/HD_73344_b_oc.svg)

![HD 73344 b folded, TESS](figures/HD_73344_b_tess_fold.svg)

![HD 73344 b folded, K2](figures/HD_73344_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 73344 b subtracted; 63,414 points over 1536.72 d, white noise 202 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.35445 d | 603.1 | 5.49 | 14.83 | 3 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 23, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (378 and 745 ppm): an eclipsing binary at 60.7089 d?) |
| 12.99155 d | 383.4 | 4.39 | 13.51 | 5 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 33.1; odd/even depths differ by 4.9σ; odd/even depths differ by 4.6σ (508 and 239 ppm): an eclipsing binary at 25.9831 d?) |
| 39.67937 d | 510.8 | 5.02 | 12.89 | 2 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, -5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (234 and 784 ppm): an eclipsing binary at 79.3587 d?) |
| 57.48781 d | 513.4 | 5.02 | 12.56 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (784 and 196 ppm): an eclipsing binary at 114.9756 d?) |
| 53.38154 d | 513.4 | 5.02 | 12.56 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 73344 b subtracted; 69,315 points over 206.872 d, white noise 95.17 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 23.6. Listed: 31.71266 d (12230 ppm, SNR 76.44, 4 transits); 32.17786 d (12000 ppm, SNR 74.52, 4 transits); 30.5913 d (10460 ppm, SNR 72.25, 5 transits); 38.57425 d (10480 ppm, SNR 67.81, 4 transits); 10.994 d (6251 ppm, SNR 56.31, 11 transits); 12.87426 d (5208 ppm, SNR 48.85, 10 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.15757 d | 13980 | 2.16 | 80.63 | 3 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 751.6; odd/even depths differ by 28.7σ; odd/even depths differ by 28.9σ (9766 and 19960 ppm): an eclipsing binary at 66.3151 d?) |
| 16.57921 d | 10680 | 1.86 | 79.78 | 7 | unstable (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 637.4; odd/even depths differ by 37.9σ; odd/even depths differ by 37.9σ (15023 and 4777 ppm): an eclipsing binary at 33.1584 d?; secondary eclipse at phase 0.029, 61% of the transit's depth (SNR 50.6): a companion that bright is a star (eclipsing binary)) |
| 31.71266 d | 12230 | 2.99 | 76.44 | 4 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 653.1; odd/even depths differ by 9.4σ; odd/even depths differ by 9.5σ (10800 and 13845 ppm): an eclipsing binary at 63.4253 d?) |
| 32.17786 d | 12000 | 3 | 74.52 | 4 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 568.6; odd/even depths differ by 8.6σ; odd/even depths differ by 9.8σ (10797 and 14017 ppm): an eclipsing binary at 64.3557 d?; odd/even transits offset by 10.0 min (7.7σ): an eccentric eclipsing binary at 64.3557 d?) |
| 30.5913 d | 10460 | 3.47 | 72.25 | 5 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 700.2; odd/even depths differ by 18.5σ; odd/even depths differ by 18.6σ (13552 and 8117 ppm): an eclipsing binary at 61.1826 d?) |

![Periodogram, K2](figures/residual_k2.svg)

