# K2-141

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301235044 | 3 | 2 min | 40,733 | 2459448 to 2460828 |
| K2 | ktwo246393474 | 2 | 29 min, 59 s | 18,423 | 2457738 to 2458384 |

## K2-141 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 200 | folded (SNR 19.4) | — | 0.02054 +0.00057 −0.00055 | 86.19 +2.74 −3.27 | 0.156 +0.130 −0.113 | 2.33 +0.05 −0.05 | 0.956 +0.020 −0.020 | 422 +24 −22 | ok, 200 windows |
| K2 | 278 | 226 | 3.61 | 0.02094 +0.00023 −0.00022 | 83.73 +3.81 −2.85 | 0.257 +0.107 −0.153 | 2.37 +0.05 −0.07 | 0.928 +0.007 −0.006 | 439 +10 −9 | ok, 226 windows |

TESS: too shallow to time transit by transit; all 258 transits folded at one period: T0 2460138.04552 ± 0.000835, P 0.2803248 ± 5.88e-7 d, 419 ppm in the fold.

**All missions on one line:** 226 times over 1.8 yr; T0 2458161.195090 ± 0.000110, P 0.28032500 ± 1.1e-7 d; χ²ᵣ 1.13, scatter 4.388 min (median error 3.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): 82.32 ± 240 ms/yr (ΔBIC 5.288).

![O − C of K2-141 b](figures/K2-141_b_oc.svg)

![K2-141 b folded, TESS](figures/K2-141_b_tess_fold.svg)

![K2-141 b folded, K2](figures/K2-141_b_k2_fold.svg)

## K2-141 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 5.51) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 5.3) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.51; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.3; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-141 b, K2-141 c subtracted; 40,543 points over 1380.41 d, white noise 1032 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 10.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.07647 d | 4597 | 4.65 | 28.55 | 1 | alias (1 transit with data) |
| 33.5519 d | 4543 | 4.65 | 28.54 | 1 | alias (1 transit with data; odd/even depths differ by 11.9σ (1114 and 4587 ppm): an eclipsing binary at 67.1038 d?; odd/even transits offset by -120.5 min (9.4σ): an eccentric eclipsing binary at 67.1038 d?) |
| 14.56002 d | 4616 | 4.65 | 28.54 | 1 | alias (1 transit with data; odd/even depths differ by 11.9σ (1114 and 4584 ppm): an eclipsing binary at 29.1200 d?; odd/even transits offset by -103.1 min (7.1σ): an eccentric eclipsing binary at 29.1200 d?) |
| 40.61558 d | 4499 | 5.07 | 28.24 | 1 | untested (1 transit with data; odd/even depths differ by 11.6σ (1134 and 4599 ppm): an eclipsing binary at 81.2312 d?; odd/even transits offset by -102.6 min (6.7σ): an eccentric eclipsing binary at 81.2312 d?) |
| 39.87945 d | 2741 | 3.34 | 24.24 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 34, -12.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-141 b, K2-141 c subtracted; 18,200 points over 645.876 d, white noise 207.6 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.08841 d | 527.4 | 5.19 | 11.28 | 4 | residue (one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (840 and 465 ppm): an eclipsing binary at 44.1768 d?) |
| 41.39334 d | 693.6 | 3.78 | 10.03 | 2 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (558 and 1124 ppm): an eclipsing binary at 82.7867 d?) |
| 49.70131 d | 558.6 | 4.96 | 9.95 | 2 | residue (single event: one transit carries 52% of the SNR²) |
| 42.60112 d | 558.6 | 4.96 | 9.95 | 2 | residue (single event: one transit carries 52% of the SNR²) |
| 45.87813 d | 558.1 | 4.96 | 9.94 | 2 | residue (single event: one transit carries 52% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

