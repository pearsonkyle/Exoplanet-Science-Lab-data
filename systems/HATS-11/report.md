# HATS-11

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 11439959 | 1 | 2 min | 15,389 | 2460803 to 2460828 |
| K2 | ktwo216414930 | 1 | 59 s | 111,257 | 2457301 to 2457383 |

## HATS-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 6.36 | 0.10592 +0.00248 −0.00250 | 88.68 +0.88 −1.13 | 0.159 +0.128 −0.105 | 6.88 +0.17 −0.20 | 4.397 +0.096 −0.088 | 11219 +532 −523 | ok, 6 windows |
| K2 | 21 | 21 | 0.629 | 0.10731 +0.00031 −0.00031 | 89.29 +0.48 −0.65 | 0.087 +0.078 −0.058 | 6.98 +0.03 −0.06 | 4.390 +0.011 −0.009 | 11516 +67 −68 | ok, 21 windows |

K2 fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**All missions on one line:** 27 times over 9.7 yr; T0 2457353.084865 ± 0.000215, P 3.61916008 ± 4.5e-6 d; χ²ᵣ 6.138, scatter 4.747 min (median error 0.825 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 347.9 ± 570 ms/yr (ΔBIC 1.008).

![O − C of HATS-11 b](figures/HATS-11_b_oc.svg)

![HATS-11 b folded, TESS](figures/HATS-11_b_tess_fold.svg)

![HATS-11 b folded, K2](figures/HATS-11_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-11 b subtracted; 15,319 points over 24.8977 d, white noise 10990 ppm; periods 0.5 to 12.449 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.18189 d | 7102 | 3.57 | 9.851 | 4 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 14.8; odd/even depths differ by 6.3σ; odd/even depths differ by 6.5σ (1970 and 11272 ppm): an eclipsing binary at 12.3638 d?) |
| 8.253445 d | 6094 | 3.6 | 9.197 | 4 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 23.5) |
| 2.060006 d | 3077 | 3.53 | 7.843 | 12 | alias (inconsistent depths: χ²/dof 9.6) |
| 3.092545 d | 3950 | 2.92 | 7.704 | 8 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 6.6σ; odd/even depths differ by 6.2σ (1253 and 7638 ppm): an eclipsing binary at 6.1851 d?) |
| 2.747953 d | 3363 | 3.29 | 7.531 | 9 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 12.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HATS-11 b subtracted; 109,275 points over 81.3375 d, white noise 1093 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 4.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.26607 d | 3502 | 2.03 | 21.27 | 3 | residue (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (2882 and 4226 ppm): an eclipsing binary at 50.5321 d?; odd/even transits offset by -14.7 min (4.2σ): an eccentric eclipsing binary at 50.5321 d?) |
| 29.54992 d | 2445 | 2.32 | 15.69 | 3 | residue (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 9.8σ (921 and 3985 ppm): an eclipsing binary at 59.0998 d?) |
| 28.0856 d | 2437 | 1.91 | 14.55 | 3 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.3σ; odd/even depths differ by 11.1σ (566 and 4297 ppm): an eclipsing binary at 56.1712 d?) |
| 17.65911 d | 1914 | 1.8 | 14.47 | 4 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 10.6σ; another planet's transit or a gap's edge?)) |
| 27.46231 d | 2355 | 2.09 | 14.35 | 3 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, -8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.7σ; odd/even depths differ by 10.9σ (700 and 4284 ppm): an eclipsing binary at 54.9246 d?) |

![Periodogram, K2](figures/residual_k2.svg)

