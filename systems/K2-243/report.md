# K2-243

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 96199085 | 2 | 2 min | 25,823 | 2459554 to 2460799 |
| K2 | ktwo201166680 | 1 | 29 min | 2,305 | 2457583 to 2457652 |

## K2-243 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 7.73) | — | 0.02342 +0.00253 −0.00442 | 88.31 +1.12 −0.93 | 0.500 +0.271 −0.331 | 16.85 +0.44 −0.42 | 4.664 +0.592 −1.129 | 548 +125 −187 | ok, 4 windows |
| K2 | 4 | not recovered (fold SNR 4.65) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 5 transits folded at one period: T0 2460178.69673 ± 0.00494, P 11.5469569 ± 0.000159 d, 2520 ppm in the fold.

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.65; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-243 b folded, TESS](figures/K2-243_b_tess_fold.svg)

## K2-243 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 21.9 | 0.02002 +0.00190 −0.00162 | 88.41 +0.22 −0.17 | 0.779 +0.077 −0.105 | 28.14 +0.73 −0.69 | 4.462 +0.715 −0.688 | 401 +80 −62 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

K2 fit: rprs sits at the edge of its prior.

**All missions on one line:** 3 times over 0.1 yr; T0 2457609.521460 ± 0.017000, P 24.94834956 ± 1.7e-2 d; χ²ᵣ 3.059, scatter 64.46 min (median error 21.9 min). No flag.

![O − C of K2-243 c](figures/K2-243_c_oc.svg)

![K2-243 c folded, K2](figures/K2-243_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-243 b, K2-243 c subtracted; 25,671 points over 1244.82 d, white noise 1917 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 5.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.70166 d | 2934 | 5.6 | 13.65 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 13.53003 d | 2934 | 5.6 | 13.65 | 2 | alias (single event: one transit carries 57% of the SNR²; odd/even depths differ by 3.2σ (2929 and 1585 ppm): an eclipsing binary at 27.0601 d?) |
| 13.24216 d | 2934 | 5.6 | 13.65 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 12.96628 d | 2934 | 5.6 | 13.65 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 12.8326 d | 2934 | 5.6 | 13.65 | 2 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-243 b, K2-243 c subtracted; 2,230 points over 69.0389 d, white noise 113.1 ppm; periods 0.5 to 27.895 d; the periodogram's noise floor is SNR 19.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.47266 d | 15680 | 0.652 | 82.53 | 0 | alias (0 transits with data) |
| 23.85422 d | 13920 | 1.82 | 78.8 | 1 | unstable (1 transit with data) |
| 25.54663 d | 14380 | 1.86 | 77.93 | 1 | unstable (1 transit with data) |
| 23.36132 d | 13350 | 2.32 | 74.01 | 1 | unstable (1 transit with data) |
| 15.77898 d | 12120 | 2.61 | 71.78 | 1 | alias (1 transit with data; odd/even depths differ by 50.5σ (11996 and -68 ppm): an eclipsing binary at 31.5580 d?) |

![Periodogram, K2](figures/residual_k2.svg)
