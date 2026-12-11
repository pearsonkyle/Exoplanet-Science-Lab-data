# K2-293

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49679172 | 2 | 2 min | 24,733 | 2459448 to 2460828 |
| K2 | ktwo246151543 | 2 | 29 min | 3,729 | 2457738 to 2458384 |

## K2-293 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 4 | 9.61 | 0.02308 +0.00085 −0.00083 | 89.29 +0.48 −0.45 | 0.310 +0.162 −0.205 | 24.62 +1.24 −1.57 | 3.948 +0.145 −0.148 | 533 +40 −38 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2457762.254782 ± 0.002890, P 13.11944328 ± 2.4e-3 d; χ²ᵣ 0.663, scatter 6.602 min (median error 9.61 min). No flag.

![O − C of K2-293 b](figures/K2-293_b_oc.svg)

![K2-293 b folded, K2](figures/K2-293_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-293 b subtracted; 24,605 points over 1380.43 d, white noise 5489 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5985384 d | 1325 | 0.476 | 5.698 | 59 | candidate |
| 2.93471 d | 1746 | 1.48 | 5.686 | 11 | candidate |
| 1.743704 d | 1782 | 0.733 | 5.559 | 20 | candidate |
| 1.879676 d | 1703 | 0.848 | 5.549 | 19 | candidate |
| 4.072941 d | 2287 | 0.975 | 5.543 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-293 b subtracted; 3,659 points over 645.762 d, white noise 167.1 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 8.15. Listed: 49.3484 d (2696 ppm, SNR 36.06, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.3484 d | 2696 | 13.2 | 36.06 | 2 | threshold (single event: one transit carries 82% of the SNR²) |
| 54.36858 d | 1913 | 5.7 | 27.99 | 2 | untested (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, -10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.6σ; odd/even depths differ by 13.3σ (754 and 2680 ppm): an eclipsing binary at 108.7372 d?) |
| 53.46076 d | 1558 | 5.7 | 26.8 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 1, -15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.1σ; odd/even depths differ by 19.2σ (225 and 2619 ppm): an eclipsing binary at 106.9215 d?) |
| 42.77302 d | 2224 | 2.87 | 24.66 | 2 | alias (single event: one transit carries 80% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 11.2σ (1139 and 3194 ppm): an eclipsing binary at 85.5460 d?) |
| 45.82927 d | 1918 | 3.16 | 24.12 | 3 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 143.9; odd/even depths differ by 16.5σ; odd/even depths differ by 16.4σ (168 and 2886 ppm): an eclipsing binary at 91.6585 d?) |

![Periodogram, K2](figures/residual_k2.svg)

