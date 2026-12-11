# K2-253

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98669309 | 2 | 2 min | 25,648 | 2459554 to 2460799 |
| K2 | ktwo228809550 | 1 | 29 min | 2,397 | 2457583 to 2457652 |

## K2-253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 16.1) | — | 0.01556 +0.00119 −0.00344 | 87.91 +1.47 −2.02 | 0.359 +0.351 −0.249 | 9.86 +0.42 −0.39 | 2.906 +0.253 −0.665 | 242 +38 −95 | ok, 9 windows |
| K2 | 14 | 14 | 1.36 | 0.11815 +0.00109 −0.00115 | 85.78 +0.26 −0.27 | 0.749 +0.023 −0.024 | 10.18 +0.34 −0.32 | 2.500 +0.032 −0.030 | 13960 +259 −271 | ok, 14 windows |

TESS: too shallow to time transit by transit; all 12 transits folded at one period: T0 2460176.93517 ± 0.00177, P 4.0014327 ± 0.0000197 d, 11600 ppm in the fold.

**All missions on one line:** 14 times over 0.2 yr; T0 2457612.010759 ± 0.000255, P 4.00148154 ± 5.5e-5 d; χ²ᵣ 1.69, scatter 2.375 min (median error 1.36 min). No flag.

No period stands out in the O − C.

![O − C of K2-253 b](figures/K2-253_b_oc.svg)

![K2-253 b folded, TESS](figures/K2-253_b_tess_fold.svg)

![K2-253 b folded, K2](figures/K2-253_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-253 b subtracted; 25,526 points over 1244.83 d, white noise 14670 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.17584 d | 7552 | 0.37 | 5.925 | 16 | candidate |
| 2.57209 d | 5175 | 0.726 | 5.485 | 15 | candidate |
| 2.770114 d | 4651 | 0.994 | 5.427 | 14 | unstable |
| 1.730402 d | 3918 | 0.817 | 4.956 | 19 | candidate |
| 3.881849 d | 3129 | 2.41 | 4.953 | 10 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-253 b subtracted; 2,328 points over 69.0389 d, white noise 444.7 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 5.15. Listed: 18.46162 d (2344 ppm, SNR 16.08, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.69363 d | 7262 | 3.04 | 18.68 | 1 |  (1 transit with data; odd/even depths differ by 11.2σ (7497 and 63 ppm): an eclipsing binary at 47.3873 d?) |
| 25.88404 d | 7220 | 3.13 | 18.57 | 1 |  (1 transit with data; odd/even depths differ by 11.7σ (7430 and 267 ppm): an eclipsing binary at 51.7681 d?) |
| 20.17278 d | 7705 | 2.09 | 17.85 | 1 | alias (1 transit with data) |
| 15.37344 d | 3631 | 4.74 | 17.28 | 3 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 88.3; odd/even depths differ by 11.8σ; odd/even depths differ by 11.9σ (1618 and 6695 ppm): an eclipsing binary at 30.7469 d?) |
| 18.46162 d | 2344 | 5.38 | 16.08 | 4 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 115.6; odd/even transits offset by 63.0 min (4.9σ): an eccentric eclipsing binary at 36.9232 d?) |

![Periodogram, K2](figures/residual_k2.svg)

