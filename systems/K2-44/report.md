# K2-44

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49427836 | 3 | 2 min | 47,090 | 2459527 to 2460285 |
| K2 | ktwo201295312 | 1 | 29 min | 3,442 | 2456810 to 2456890 |

## K2-44 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| K2 | 14 | 12 | 13.6 | 0.01755 +0.00053 −0.00051 | 87.14 +1.62 −1.26 | 0.454 +0.141 −0.239 | 9.12 +0.80 −0.84 | 4.327 +0.098 −0.099 | 308 +19 −18 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 0.2 yr; T0 2456840.002845 ± 0.001850, P 5.65653891 ± 4.8e-4 d; χ²ᵣ 0.7276, scatter 9.45 min (median error 13.6 min). No flag.

No period stands out in the O − C.

![O − C of K2-44 b](figures/K2-44_b_oc.svg)

![K2-44 b folded, K2](figures/K2-44_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-44 b subtracted; 46,930 points over 758.936 d, white noise 2697 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.212388 d | 611 | 0.486 | 5.474 | 54 | candidate |
| 2.081518 d | 624.1 | 0.809 | 5.471 | 31 | candidate |
| 2.118174 d | 744.4 | 0.532 | 5.342 | 32 | candidate |
| 1.008876 d | 359.5 | 1.01 | 5.06 | 64 | candidate |
| 0.7886022 d | 474.7 | 0.44 | 5.031 | 84 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-44 b subtracted; 3,380 points over 79.9293 d, white noise 89.61 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 7.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.11268 d | 1521 | 5.88 | 34.73 | 1 |  (1 transit with data) |
| 22.61795 d | 679.9 | 5.61 | 27.67 | 4 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 284.1; odd/even depths differ by 28.5σ; odd/even depths differ by 28.1σ (-9 and 1388 ppm): an eclipsing binary at 45.2359 d?) |
| 23.14114 d | 704.2 | 5.1 | 26.61 | 4 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 260.8; odd/even depths differ by 27.3σ; odd/even depths differ by 27.6σ (7 and 1474 ppm): an eclipsing binary at 46.2823 d?) |
| 24.49911 d | 650.3 | 6.26 | 24.8 | 4 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 205.0; odd/even depths differ by 18.3σ; odd/even depths differ by 18.7σ (174 and 1207 ppm): an eclipsing binary at 48.9982 d?; odd/even transits offset by 122.7 min (3.7σ): an eccentric eclipsing binary at 48.9982 d?) |
| 15.07814 d | 470.1 | 5.32 | 22.57 | 6 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 228.0; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (317 and 596 ppm): an eclipsing binary at 30.1563 d?) |

![Periodogram, K2](figures/residual_k2.svg)

