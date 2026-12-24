# K2-278

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422334505 | 1 | 2 min | 11,507 | 2460775 to 2460799 |
| K2 | ktwo212418133 | 2 | 29 min | 6,211 | 2457217 to 2458247 |

## K2-278 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.21) | — | — | — | — | — | — | — | not run |
| K2 | 42 | folded (SNR 16.1) | — | 0.01675 +0.00071 −0.00063 | 88.12 +1.27 −1.73 | 0.210 +0.194 −0.142 | 6.43 +0.22 −0.19 | 3.931 +0.132 −0.246 | 280 +24 −21 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.21; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 45 transits folded at one period: T0 2457733.01896 ± 0.00287, P 3.3322312 ± 0.0000322 d, 319 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-278 b folded, K2](figures/K2-278_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-278 b subtracted; 11,431 points over 23.7109 d, white noise 5190 ppm; periods 0.5 to 10.732 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7815998 d | 1379 | 1.14 | 6.226 | 22 | candidate |
| 1.564069 d | 1804 | 1.1 | 5.667 | 11 | alias |
| 2.8517 d | 3417 | 0.455 | 5.578 | 7 | candidate |
| 3.130408 d | 2012 | 1.64 | 5.464 | 6 | alias |
| 9.393323 d | 2911 | 1.5 | 5.39 | 3 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-278 b subtracted; 5,830 points over 1028.34 d, white noise 180.8 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 14.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.19755 d | 7727 | 5.19 | 57.83 | 1 |  (1 transit with data; odd/even depths differ by 35.9σ (1656 and 7754 ppm): an eclipsing binary at 94.3951 d?; odd/even transits offset by 187.2 min (31.1σ): an eccentric eclipsing binary at 94.3951 d?) |
| 43.08787 d | 3622 | 5.63 | 46.38 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 23, 26.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.6σ; odd/even depths differ by 36.1σ (6999 and 1481 ppm): an eclipsing binary at 86.1757 d?; odd/even transits offset by -94.1 min (13.2σ): an eccentric eclipsing binary at 86.1757 d?) |
| 61.94101 d | 2823 | 5.16 | 39.47 | 3 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 985.5; odd/even depths differ by 31.0σ; odd/even depths differ by 35.8σ (4653 and 5 ppm): an eclipsing binary at 123.8820 d?) |
| 58.28918 d | 2307 | 5.63 | 38.59 | 3 | candidate (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 980.2; odd/even depths differ by 16.8σ; odd/even depths differ by 16.0σ (3399 and 1481 ppm): an eclipsing binary at 116.5784 d?; odd/even transits offset by 28.6 min (4.6σ): an eccentric eclipsing binary at 116.5784 d?) |
| 32.15458 d | 7056 | 1.35 | 36.19 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
