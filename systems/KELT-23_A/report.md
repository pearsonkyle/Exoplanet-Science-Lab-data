# KELT-23 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 458478250 | 19 | 2 min | 273,364 | 2458683 to 2460610 |

## KELT-23 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 170 | 169 | 0.253 | 0.13301 +0.00029 −0.00025 | 85.99 +0.06 −0.07 | 0.530 +0.007 −0.006 | 7.58 +0.02 −0.03 | 2.288 +0.003 −0.003 | 17692 +77 −66 | ok, 85 windows |

TESS fit: 85 of 169 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 169 times over 5.3 yr; T0 2459624.366290 ± 0.000014, P 2.25528768 ± 4.8e-8 d; χ²ᵣ 0.8419, scatter 0.2361 min (median error 0.253 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5.168 ± 5.6 ms/yr (ΔBIC 4.28).

![O − C of KELT-23 A b](figures/KELT-23_A_b_oc.svg)

![KELT-23 A b folded, TESS](figures/KELT-23_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-23 A b subtracted; 272,128 points over 1926.95 d, white noise 893.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Listed: 100.0174 d (1779 ppm, SNR 16.57, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.82656 d | 1943 | 1.45 | 16.96 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ) |
| 100.0174 d | 1779 | 1.72 | 16.57 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.7σ; odd/even depths differ by 14.7σ (3400 and 246 ppm): an eclipsing binary at 200.0347 d?) |
| 57.8254 d | 1528 | 1.25 | 14.64 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, 15.3σ; another planet's transit or a gap's edge?)) |
| 46.66625 d | 1131 | 1.53 | 13.43 | 4 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 7.4σ (1542 and 112 ppm): an eclipsing binary at 93.3325 d?) |
| 79.46797 d | 1006 | 1.68 | 12.67 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 11.0σ (1911 and 161 ppm): an eclipsing binary at 158.9359 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
