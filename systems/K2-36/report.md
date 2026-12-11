# K2-36

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363445121 | 2 | 2 min | 33,140 | 2459527 to 2459579 |
| K2 | ktwo201713348 | 1 | 29 min | 3,306 | 2456811 to 2456890 |

## K2-36 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| K2 | 47 | folded (SNR 14.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 56 transits folded at one period: T0 2456850.72311 ± 0.000856, P 1.4224325 ± 0.0000529 d, 315 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-36 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| K2 | 11 | 10 | 2.31 | 0.08910 +0.65352 −0.01010 | 86.47 +0.07 −2.37 | 1.006 +0.683 −0.015 | 16.40 +0.16 −0.17 | 1.059 +0.028 −0.031 | 7938 +543545 −1697 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

K2 fit: rprs sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 10 times over 0.2 yr; T0 2456844.885768 ± 0.000570, P 5.34076756 ± 1.4e-4 d; χ²ᵣ 1.468, scatter 5.215 min (median error 2.31 min). No flag.

No period stands out in the O − C.

![O − C of K2-36 c](figures/K2-36_c_oc.svg)

![K2-36 c folded, K2](figures/K2-36_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-36 b, K2-36 c subtracted; 33,035 points over 52.1425 d, white noise 2745 ppm; periods 0.5 to 26.071 d; the periodogram's noise floor is SNR 4.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.20936 d | 6520 | 8.83 | 24.01 | 2 | candidate (single event: one transit carries 95% of the SNR²) |
| 13.30495 d | 7387 | 3.32 | 18.77 | 1 | alias (1 transit with data) |
| 12.85911 d | 3342 | 3.05 | 14.02 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 1, 10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 13.0σ (7684 and 1118 ppm): an eclipsing binary at 25.7182 d?) |
| 18.19483 d | 2823 | 3.46 | 13 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (1148 and 3750 ppm): an eclipsing binary at 36.3897 d?) |
| 10.86162 d | 1967 | 4 | 12.23 | 5 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (3266 and 1025 ppm): an eclipsing binary at 21.7232 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-36 b, K2-36 c subtracted; 3,187 points over 79.7657 d, white noise 114.2 ppm; periods 0.5 to 39.883 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.21516 d | 2093 | 1.45 | 20.32 | 2 | residue (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, -7.7σ; another planet's transit or a gap's edge?)) |
| 18.89975 d | 2402 | 1.43 | 19.5 | 1 |  (1 transit with data) |
| 17.3824 d | 1473 | 0.764 | 16.67 | 0 |  (0 transits with data) |
| 2.842419 d | 1274 | 0.174 | 14.34 | 0 |  (0 transits with data) |
| 15.44372 d | 2519 | 0.514 | 14.21 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

