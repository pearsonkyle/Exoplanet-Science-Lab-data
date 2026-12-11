# HATS-40

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172598832 | 7 | 30 min, 2 min | 75,304 | 2458468 to 2461345 |

## HATS-40 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 37 | 9.91 | 0.06860 +0.00114 −0.00109 | 86.87 +2.01 −2.18 | 0.266 +0.162 −0.168 | 4.88 +0.15 −0.27 | 5.336 +0.061 −0.063 | 4706 +158 −148 | ok, 37 windows |

**All missions on one line:** 37 times over 7.8 yr; T0 2460566.442605 ± 0.001030, P 3.26428163 ± 3.2e-6 d; χ²ᵣ 0.9998, scatter 10.73 min (median error 9.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): -762.9 ± 362 ms/yr (ΔBIC -0.8236).

![O − C of HATS-40 b](figures/HATS-40_b_oc.svg)

![HATS-40 b folded, TESS](figures/HATS-40_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-40 b subtracted; 74,359 points over 2876.95 d, white noise 6068 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.71825 d | 5042 | 2.57 | 8.804 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 87.86086 d | 5042 | 2.57 | 8.804 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 82.69257 d | 5042 | 2.57 | 8.804 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 75.98777 d | 5036 | 2.57 | 8.804 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 85.19841 d | 5035 | 2.57 | 8.803 | 2 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

