# K2-372

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 333800257 | 4 | 2 min | 62,793 | 2459500 to 2460286 |
| K2 | ktwo211490999 | 3 | 29 min | 8,932 | 2457140 to 2458302 |

## K2-372 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| K2 | 19 | 17 | 7.27 | 0.03135 +0.00067 −0.00066 | 89.35 +0.46 −0.42 | 0.228 +0.132 −0.160 | 19.99 +0.50 −0.76 | 3.774 +0.072 −0.064 | 983 +43 −41 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.2 yr; T0 2457677.908722 ± 0.001830, P 9.84385281 ± 3.4e-5 d; χ²ᵣ 2.133, scatter 17.5 min (median error 7.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 29600 ± 24200 ms/yr (ΔBIC -0.3547).

![O − C of K2-372 b](figures/K2-372_b_oc.svg)

![K2-372 b folded, K2](figures/K2-372_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-372 b subtracted; 62,594 points over 785.162 d, white noise 6616 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.94166 d | 1786 | 3.27 | 5.845 | 6 | candidate |
| 10.87167 d | 2672 | 0.914 | 5.746 | 9 | alias |
| 10.69641 d | 2042 | 1.53 | 5.676 | 9 | unstable |
| 7.64805 d | 2556 | 0.741 | 5.567 | 11 | alias |
| 8.163827 d | 1904 | 1.48 | 5.522 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-372 b subtracted; 8,692 points over 1162.71 d, white noise 202.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.92895 d | 26820 | 2.35 | 101.1 | 1 | alias (1 transit with data) |
| 99.96781 d | 10780 | 5.72 | 84.93 | 1 |  (1 transit with data) |
| 64.44884 d | 15470 | 1.35 | 80.88 | 1 | alias (1 transit with data) |
| 50.02623 d | 11650 | 2.77 | 77.12 | 1 | threshold (1 transit with data) |
| 56.75377 d | 8650 | 0.934 | 57.15 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
