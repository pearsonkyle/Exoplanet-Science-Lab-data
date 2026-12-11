# K2-374

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 321285788 | 5 | 2 min, 3 min | 63,257 | 2459500 to 2461063 |
| K2 | ktwo211732116 | 1 | 29 min | 3,419 | 2458096 to 2458175 |

## K2-374 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 17 | folded (SNR 7.68) | — | 0.01070 +0.00182 −0.00196 | 87.16 +1.46 −1.12 | 0.569 +0.217 −0.298 | 11.46 +0.38 −0.37 | 2.522 +0.384 −0.584 | 114 +42 −38 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 17 transits folded at one period: T0 2458135.85863 ± 0.00269, P 4.5198279 ± 0.000534 d, 225 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-374 b folded, K2](figures/K2-374_b_k2_fold.svg)

## K2-374 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 3 | 8.43 | 0.02321 +0.00092 −0.00088 | 88.65 +0.15 −0.14 | 0.638 +0.054 −0.057 | 27.08 +0.87 −0.95 | 3.717 +0.150 −0.192 | 539 +44 −40 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2458125.670742 ± 0.003000, P 16.43257838 ± 2.9e-3 d; χ²ᵣ 0.001902, scatter 0.2315 min (median error 8.43 min). No flag.

![O − C of K2-374 c](figures/K2-374_c_oc.svg)

![K2-374 c folded, K2](figures/K2-374_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-374 b, K2-374 c subtracted; 63,015 points over 1562.58 d, white noise 4015 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.06705 d | 1206 | 3.46 | 5.896 | 5 | alias (single event: one transit carries 53% of the SNR²) |
| 6.423386 d | 1205 | 1.23 | 5.724 | 13 | candidate |
| 0.6257349 d | 458.2 | 0.719 | 5.451 | 144 | candidate |
| 3.503254 d | 1245 | 0.528 | 5.404 | 26 | candidate |
| 23.73103 d | 1249 | 3.1 | 5.296 | 4 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-374 b, K2-374 c subtracted; 3,309 points over 78.9627 d, white noise 112.1 ppm; periods 0.5 to 39.481 d; the periodogram's noise floor is SNR 7.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.18951 d | 3905 | 1.42 | 32.43 | 1 | threshold (1 transit with data) |
| 19.23791 d | 4424 | 0.863 | 31.64 | 0 | alias (0 transits with data) |
| 38.0945 d | 3708 | 1.81 | 31.62 | 1 | alias (1 transit with data) |
| 20.22018 d | 4533 | 0.741 | 31.59 | 0 | alias (0 transits with data) |
| 31.07331 d | 3598 | 2.01 | 31.4 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

