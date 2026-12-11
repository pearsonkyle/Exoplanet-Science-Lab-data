# K2-288 B

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 640381384 | 5 | 2 min | 73,904 | 2459448 to 2460259 |
| K2 | ktwo210693462 | 1 | 29 min | 3,119 | 2457062 to 2457133 |

## K2-288 B b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.78) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 5.37 | 0.04013 +0.00161 −0.00165 | 89.71 +0.17 −0.12 | 0.471 +0.152 −0.252 | 93.06 +8.28 −8.48 | 2.383 +0.126 −0.126 | 1611 +132 −129 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.78; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.2 yr; T0 2457126.186188 ± 0.011100, P 31.39120098 ± 1.2e-2 d; χ²ᵣ 30.2, scatter 35.41 min (median error 5.37 min). No flag.

![O − C of K2-288 B b](figures/K2-288_B_b_oc.svg)

![K2-288 B b folded, K2](figures/K2-288_B_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-288 B b subtracted; 73,629 points over 811.659 d, white noise 27500 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.74. Listed: 64.2829 d (40230 ppm, SNR 10.81, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.96985 d | 38700 | 1.39 | 10.85 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (20642 and 59917 ppm): an eclipsing binary at 89.9397 d?) |
| 40.23619 d | 38700 | 1.39 | 10.85 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (20641 and 59919 ppm): an eclipsing binary at 80.4724 d?) |
| 42.47153 d | 38670 | 1.39 | 10.84 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 64.2829 d | 40230 | 1.27 | 10.81 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 59.33806 d | 40230 | 1.27 | 10.81 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (20926 and 62620 ppm): an eclipsing binary at 118.6761 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-288 B b subtracted; 3,053 points over 70.7346 d, white noise 176.2 ppm; periods 0.5 to 35.367 d; the periodogram's noise floor is SNR 7.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7560911 d | 18130 | 0.134 | 21.45 | 0 | threshold (0 transits with data) |
| 0.5108615 d | 28520 | 0.17 | 21 | 0 | threshold (0 transits with data) |
| 0.5721125 d | 37750000000 | 0.175 | 20.99 | 0 | threshold (0 transits with data) |
| 0.9194675 d | 1120000000000 | 0.204 | 20.99 | 0 | threshold (0 transits with data) |
| 0.8582866 d | 261700 | 0.184 | 20.99 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

