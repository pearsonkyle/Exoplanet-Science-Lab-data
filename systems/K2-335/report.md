# K2-335

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21247758 | 5 | 2 min, 3 min | 63,388 | 2459500 to 2461062 |
| K2 | ktwo211743874 | 2 | 29 min | 5,698 | 2457140 to 2458302 |

## K2-335 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.98) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 10 | 13.6 | 0.01731 +0.00061 −0.00070 | 88.23 +0.41 −0.32 | 0.561 +0.079 −0.112 | 18.23 +0.96 −0.91 | 4.393 +0.195 −0.220 | 300 +22 −24 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.98; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.1 yr; T0 2457627.247076 ± 0.006710, P 12.28337774 ± 1.5e-4 d; χ²ᵣ 5.533, scatter 29.92 min (median error 13.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 131900 ± 281000 ms/yr (ΔBIC 1.083).

![O − C of K2-335 b](figures/K2-335_b_oc.svg)

![K2-335 b folded, K2](figures/K2-335_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-335 b subtracted; 63,157 points over 1561.83 d, white noise 3659 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 23.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.75619 d | 15040 | 10.3 | 33.97 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 40.34667 d | 15040 | 10.3 | 33.97 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 39.31214 d | 14400 | 7.33 | 33.78 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 10.5σ (15258 and 4712 ppm): an eclipsing binary at 78.6243 d?) |
| 52.86664 d | 10270 | 2.91 | 28.27 | 3 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 121.4; odd/even depths differ by 15.2σ; odd/even depths differ by 16.2σ (15262 and 2982 ppm): an eclipsing binary at 105.7333 d?; odd/even transits offset by -76.7 min (4.7σ): an eccentric eclipsing binary at 105.7333 d?) |
| 10.22059 d | 1914 | 3.54 | 14.57 | 10 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 152, 27.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 11.0σ (557 and 3452 ppm): an eclipsing binary at 20.4412 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-335 b subtracted; 5,629 points over 1162.69 d, white noise 98.36 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 15.4. Listed: 44.47679 d (1553 ppm, SNR 55.28, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.49819 d | 1902 | 5.11 | 60.32 | 3 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 1101.4; odd/even depths differ by 41.0σ; odd/even depths differ by 42.0σ (11 and 2915 ppm): an eclipsing binary at 138.9964 d?) |
| 74.12971 d | 1887 | 5.55 | 59.68 | 3 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 1152.8; odd/even depths differ by 40.3σ; odd/even depths differ by 42.0σ (911 and 3682 ppm): an eclipsing binary at 148.2594 d?; odd/even transits offset by 46.4 min (16.5σ): an eccentric eclipsing binary at 148.2594 d?) |
| 61.77435 d | 1787 | 6.11 | 59.65 | 3 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 1137.8; odd/even depths differ by 42.8σ; odd/even depths differ by 43.8σ (1 and 2839 ppm): an eclipsing binary at 123.5487 d?) |
| 65.40827 d | 1734 | 6.63 | 59.61 | 3 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 1084.7; odd/even depths differ by 39.6σ; odd/even depths differ by 42.3σ (870 and 3531 ppm): an eclipsing binary at 130.8165 d?; odd/even transits offset by 51.6 min (7.1σ): an eccentric eclipsing binary at 130.8165 d?) |
| 55.59703 d | 1770 | 6.1 | 59.5 | 3 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 1138.9; odd/even depths differ by 42.6σ; odd/even depths differ by 42.8σ (49 and 2834 ppm): an eclipsing binary at 111.1941 d?) |

![Periodogram, K2](figures/residual_k2.svg)

