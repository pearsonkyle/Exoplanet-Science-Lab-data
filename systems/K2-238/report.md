# K2-238

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 404243877 | 2 | 2 min | 22,584 | 2459448 to 2460233 |
| K2 | ktwo246067459 | 2 | 29 min, 59 s | 18,125 | 2457739 to 2458384 |

## K2-238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 7.61 | 0.07943 +0.00300 −0.00302 | 84.41 +1.84 −1.53 | 0.629 +0.090 −0.155 | 6.49 +0.76 −0.67 | 3.344 +0.129 −0.103 | 6309 +486 −470 | ok, 9 windows |
| K2 | 24 | 23 | 4.28 | 0.07938 +0.00174 −0.00256 | 84.70 +1.73 −1.05 | 0.591 +0.070 −0.151 | 6.40 +0.65 −0.44 | 3.485 +0.064 −0.071 | 6301 +280 −400 | ok, 23 windows |

**All missions on one line:** 32 times over 6.8 yr; T0 2458141.091063 ± 0.000787, P 3.20469056 ± 4.2e-6 d; χ²ᵣ 2.799, scatter 10.54 min (median error 4.53 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -97.56 ± 327 ms/yr (ΔBIC 3.216).

![O − C of K2-238 b](figures/K2-238_b_oc.svg)

![K2-238 b folded, TESS](figures/K2-238_b_tess_fold.svg)

![K2-238 b folded, K2](figures/K2-238_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-238 b subtracted; 22,462 points over 785.211 d, white noise 7407 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5353535 d | 1600 | 0.919 | 7.471 | 58 | alias |
| 0.6017437 d | 1911 | 0.71 | 7.431 | 52 | threshold |
| 0.8701675 d | 2359 | 0.6 | 7.011 | 36 | candidate |
| 1.070505 d | 2517 | 0.644 | 6.955 | 29 | alias |
| 0.8028066 d | 1937 | 0.766 | 6.853 | 40 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-238 b subtracted; 17,804 points over 645.218 d, white noise 840.7 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 21.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.49646 d | 15150 | 2.52 | 42.88 | 2 | untested (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.2σ (-93 and 15097 ppm): an eclipsing binary at 104.9929 d?) |
| 53.49019 d | 13600 | 2.52 | 40.86 | 2 | untested (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.5σ (15796 and 4569 ppm): an eclipsing binary at 106.9804 d?) |
| 46.04002 d | 13570 | 2.97 | 39.34 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.2σ (15446 and 8154 ppm): an eclipsing binary at 92.0800 d?) |
| 54.41093 d | 13550 | 2.97 | 39.33 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.2σ (15444 and 8163 ppm): an eclipsing binary at 108.8219 d?) |
| 49.87669 d | 13620 | 2.97 | 39.31 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -7.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

