# K2-88

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 113979956 | 3 | 2 min | 43,467 | 2459448 to 2459524 |
| K2 | ktwo210750726 | 1 | 29 min | 3,091 | 2457062 to 2457133 |

## K2-88 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| K2 | 14 | 13 | 3.74 | 0.04504 +0.00131 −0.00147 | 89.17 +0.58 −0.84 | 0.274 +0.229 −0.188 | 25.07 +1.58 −2.30 | 1.087 +0.048 −0.045 | 2028 +120 −130 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 0.2 yr; T0 2457098.504215 ± 0.000767, P 4.61245116 ± 1.9e-4 d; χ²ᵣ 1.418, scatter 4.669 min (median error 3.74 min). No flag.

No period stands out in the O − C.

![O − C of K2-88 b](figures/K2-88_b_oc.svg)

![K2-88 b folded, K2](figures/K2-88_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-88 b subtracted; 43,333 points over 76.7137 d, white noise 9387 ppm; periods 0.5 to 38.357 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.985085 d | 4259 | 0.229 | 5.623 | 30 | candidate |
| 2.508485 d | 4349 | 0.246 | 5.248 | 24 | candidate |
| 2.222936 d | 4089 | 0.235 | 5.206 | 27 | candidate |
| 0.6270951 d | 2419 | 0.185 | 5.168 | 97 | candidate |
| 3.50184 d | 2895 | 0.602 | 4.809 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-88 b subtracted; 3,013 points over 70.7755 d, white noise 324 ppm; periods 0.5 to 35.388 d; the periodogram's noise floor is SNR 3.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.40853 d | 1506 | 4 | 12.5 | 2 | residue (single event: one transit carries 74% of the SNR²) |
| 11.80561 d | 780.2 | 4.22 | 11.38 | 6 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 13.8; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (1020 and 582 ppm): an eclipsing binary at 23.6112 d?) |
| 29.34931 d | 1173 | 4.08 | 10.98 | 3 | residue (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 2, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.6σ (1817 and 683 ppm): an eclipsing binary at 58.6986 d?) |
| 17.70707 d | 882.4 | 4.4 | 10.85 | 4 | residue (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 3, -7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (290 and 1410 ppm): an eclipsing binary at 35.4141 d?) |
| 27.3611 d | 1745 | 3.46 | 10.6 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

