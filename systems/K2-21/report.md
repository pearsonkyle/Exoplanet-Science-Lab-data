# K2-21

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 240766850 | 2 | 2 min | 25,662 | 2459448 to 2460829 |
| K2 | ktwo206011691 | 1 | 29 min | 2,984 | 2456978 to 2457046 |

## K2-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.27) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 8.97 | 0.02475 +0.00103 −0.00102 | 89.10 +0.52 −0.39 | 0.380 +0.137 −0.217 | 25.48 +1.33 −1.38 | 2.491 +0.129 −0.121 | 613 +52 −49 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.27; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457017.401562 ± 0.007820, P 9.32094429 ± 3.7e-3 d; χ²ᵣ 12.29, scatter 27.81 min (median error 8.97 min). Flags: excess scatter.

![O − C of K2-21 b](figures/K2-21_b_oc.svg)

![K2-21 b folded, K2](figures/K2-21_b_k2_fold.svg)

## K2-21 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 5.32 | 0.03429 +0.00162 −0.00141 | 88.85 +0.24 −0.22 | 0.582 +0.082 −0.107 | 35.98 +1.95 −2.08 | 2.330 +0.124 −0.111 | 1176 +113 −95 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457019.474024 ± 0.001850, P 15.50051405 ± 2.9e-3 d; χ²ᵣ 0.09291, scatter 0.9063 min (median error 5.32 min). No flag.

![O − C of K2-21 c](figures/K2-21_c_oc.svg)

![K2-21 c folded, K2](figures/K2-21_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-21 b, K2-21 c subtracted; 25,547 points over 1380.84 d, white noise 2282 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.762753 d | 916.3 | 0.775 | 6.004 | 12 | candidate |
| 3.895226 d | 1245 | 0.527 | 5.784 | 9 | alias |
| 1.887141 d | 1043 | 0.343 | 5.74 | 19 | candidate |
| 6.367495 d | 1541 | 0.703 | 5.554 | 4 | candidate |
| 1.539244 d | 672.8 | 0.655 | 5.496 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-21 b, K2-21 c subtracted; 2,891 points over 68.4464 d, white noise 139.1 ppm; periods 0.5 to 34.223 d; the periodogram's noise floor is SNR 6.59. Listed: 28.08016 d (3460 ppm, SNR 34.25, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.08016 d | 3460 | 3.75 | 34.25 | 2 | threshold (single event: one transit carries 68% of the SNR²; odd/even depths differ by 3.3σ (3344 and 4138 ppm): an eclipsing binary at 56.1603 d?; odd/even transits offset by 13.1 min (7.5σ): an eccentric eclipsing binary at 56.1603 d?) |
| 23.99448 d | 3428 | 3.04 | 26.95 | 1 | alias (1 transit with data) |
| 22.58802 d | 3654 | 2.74 | 26.83 | 1 | alias (1 transit with data) |
| 21.4035 d | 5040 | 0.65 | 22.46 | 0 | alias (0 transits with data) |
| 13.85754 d | 2799 | 0.872 | 22.12 | 0 | unstable (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

