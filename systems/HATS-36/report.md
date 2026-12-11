# HATS-36

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 119262291 | 1 | 2 min | 15,242 | 2460804 to 2460828 |
| K2 | ktwo215969174 | 1 | 29 min | 3,228 | 2457302 to 2457383 |

## HATS-36 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 8.8 | 0.10923 +0.00339 −0.00300 | 88.87 +0.75 −0.77 | 0.199 +0.138 −0.132 | 10.15 +0.27 −0.26 | 3.409 +0.094 −0.091 | 11931 +752 −647 | ok, 6 windows |
| K2 | 17 | 17 | 0.757 | 0.10720 +0.00109 −0.00093 | 88.81 +0.77 −0.65 | 0.212 +0.105 −0.135 | 10.13 +0.18 −0.27 | 3.434 +0.020 −0.022 | 11492 +236 −198 | ok, 17 windows |

**All missions on one line:** 23 times over 9.6 yr; T0 2457352.039972 ± 0.000186, P 4.17523720 ± 4.3e-6 d; χ²ᵣ 2.399, scatter 3.849 min (median error 1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6.7 ± 613 ms/yr (ΔBIC 3.135).

![O − C of HATS-36 b](figures/HATS-36_b_oc.svg)

![HATS-36 b folded, TESS](figures/HATS-36_b_tess_fold.svg)

![HATS-36 b folded, K2](figures/HATS-36_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-36 b subtracted; 15,171 points over 24.7824 d, white noise 13550 ppm; periods 0.5 to 12.391 d; the periodogram's noise floor is SNR 2.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8054722 d | 1716 | 1.99 | 4.456 | 27 | candidate |
| 3.003637 d | 4358 | 1.31 | 4.41 | 7 | unstable |
| 1.103715 d | 4498 | 0.465 | 4.347 | 19 | candidate |
| 2.529649 d | 5285 | 0.78 | 4.288 | 8 | unstable |
| 0.505631 d | 3619 | 0.319 | 4.269 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HATS-36 b subtracted; 3,082 points over 81.1346 d, white noise 285.1 ppm; periods 0.5 to 40.567 d; the periodogram's noise floor is SNR 15.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.84485 d | 10940 | 4.53 | 79.11 | 1 | alias (1 transit with data) |
| 27.22173 d | 10920 | 4.22 | 78.61 | 1 | alias (1 transit with data) |
| 38.48089 d | 11050 | 4.74 | 77.82 | 1 | alias (1 transit with data) |
| 40.4722 d | 10910 | 4.82 | 77.45 | 1 | alias (1 transit with data; odd/even depths differ by 45.9σ (264 and 10919 ppm): an eclipsing binary at 80.9444 d?) |
| 31.12586 d | 10670 | 5.2 | 74.67 | 1 | alias (1 transit with data; odd/even depths differ by 46.2σ (73 and 10673 ppm): an eclipsing binary at 62.2517 d?) |

![Periodogram, K2](figures/residual_k2.svg)

