# GJ 143

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279741379 | 15 | 2 min | 251,372 | 2458325 to 2460988 |

## GJ 143 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 1.62 | 0.03744 +0.00045 −0.00038 | 89.31 +0.06 −0.06 | 0.673 +0.033 −0.033 | 60.14 +2.36 −2.41 | 3.316 +0.026 −0.023 | 1402 +34 −28 | ok, 12 windows |

**All missions on one line:** 12 times over 7.2 yr; T0 2459703.622652 ± 0.000578, P 35.61343673 ± 2.4e-5 d; χ²ᵣ 4.032, scatter 8.393 min (median error 1.62 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2595 ± 1940 ms/yr (ΔBIC -4.714).

![O − C of GJ 143 b](figures/GJ_143_b_oc.svg)

![GJ 143 b folded, TESS](figures/GJ_143_b_tess_fold.svg)

## HD 21749 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 15.1) | — | 0.01287 +0.00049 −0.00048 | 88.87 +0.36 −0.32 | 0.420 +0.096 −0.127 | 21.22 +0.93 −0.97 | 2.581 +0.095 −0.068 | 166 +13 −12 | ok, 45 windows |

TESS: too shallow to time transit by transit; all 61 transits folded at one period: T0 2459656.54251 ± 0.00223, P 7.7897735 ± 0.0000226 d, 157 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 21749 c folded, TESS](figures/HD_21749_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 143 b, HD 21749 c subtracted; 250,081 points over 2662.95 d, white noise 366.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.59704 d | 1288 | 3.61 | 21.16 | 2 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 12.5σ (910 and 2820 ppm): an eclipsing binary at 199.1941 d?) |
| 82.79696 d | 2775 | 1.57 | 19.8 | 1 |  (1 transit with data) |
| 78.4007 d | 651.8 | 2.53 | 15.86 | 4 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 10, -11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.7σ; odd/even depths differ by 15.3σ (1264 and 19 ppm): an eclipsing binary at 156.8014 d?) |
| 40.28759 d | 775.4 | 0.805 | 14.37 | 5 | unstable (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 123.4; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (1064 and 479 ppm): an eclipsing binary at 80.5752 d?) |
| 59.73398 d | 474.5 | 2.41 | 13.73 | 5 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 78.9; odd/even depths differ by 10.0σ; odd/even depths differ by 10.0σ (754 and 47 ppm): an eclipsing binary at 119.4680 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

