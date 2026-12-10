# HAT-P-27

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 461239485 | 1 | 2 min | 7,230 | 2459693 to 2459718 |

## HAT-P-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.2 | 0.11907 +0.00547 −0.00319 | 85.08 +0.35 −0.45 | 0.853 +0.029 −0.023 | 9.94 +0.50 −0.54 | 1.698 +0.051 −0.046 | 14177 +1333 −749 | ok, 3 windows |

**All missions on one line:** 3 times over 0.0 yr; T0 2459705.872788 ± 0.000634, P 3.03903660 ± 3.0e-4 d; χ²ᵣ 1.744, scatter 0.9162 min (median error 1.2 min). No flag.

![O − C of HAT-P-27 b](figures/HAT-P-27_b_oc.svg)

![HAT-P-27 b folded, TESS](figures/HAT-P-27_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-27 b subtracted; 7,166 points over 24.5387 d, white noise 2500 ppm; periods 0.5 to 6.9834 d; the periodogram's noise floor is SNR 3.87. Listed: 1.199022 d (2059 ppm, SNR 12.04, 9 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.199022 d | 2059 | 0.938 | 12.04 | 9 | threshold (odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (2698 and 1572 ppm): an eclipsing binary at 2.3980 d?) |
| 2.397776 d | 2718 | 0.927 | 10.52 | 4 | alias |
| 0.5994644 d | 1109 | 0.921 | 8.894 | 17 | alias (inconsistent depths: χ²/dof 5.3; odd/even depths differ by 8.0σ; odd/even depths differ by 7.7σ (164 and 2085 ppm): an eclipsing binary at 1.1989 d?) |
| 3.596918 d | 3066 | 0.867 | 8.382 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 5.594935 d | 2763 | 0.928 | 7.815 | 2 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

