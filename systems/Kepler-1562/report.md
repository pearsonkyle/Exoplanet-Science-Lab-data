# Kepler-1562

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271040678 | 2 | 2 min | 34,514 | 2460507 to 2460559 |
| Kepler | kplr009897364 | 4 | 29 min | 17,468 | 2455277 to 2456204 |

## Kepler-1562 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| Kepler | 6 | 6 | 19.2 | 0.03070 +0.00113 −0.00101 | 89.54 +0.27 −0.25 | 0.353 +0.152 −0.211 | 43.56 +2.25 −2.94 | 10.904 +0.364 −0.436 | 942 +71 −61 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 2.5 yr; T0 2455662.464949 ± 0.005420, P 64.27294554 ± 9.2e-4 d; χ²ᵣ 0.9975, scatter 17.54 min (median error 19.2 min). No flag.

![O − C of Kepler-1562 b](figures/Kepler-1562_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1562 b folded, Kepler](figures/Kepler-1562_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1562 b subtracted; 34,339 points over 52.654 d, white noise 26930 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5080618 d | 1379 | 6.76 | 6.236 | 98 | candidate |
| 3.558301 d | 4681 | 4.19 | 6.132 | 13 | alias |
| 7.114785 d | 5897 | 3.96 | 5.888 | 8 | candidate |
| 2.036374 d | 5013 | 2.07 | 5.837 | 23 | candidate |
| 14.21505 d | 8528 | 3.61 | 5.706 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1562 b subtracted; 17,414 points over 927.771 d, white noise 388.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.29024 d | 523.2 | 2.32 | 5.802 | 5 | candidate |
| 53.68101 d | 406.4 | 1.94 | 5.239 | 8 | candidate |
| 44.53667 d | 421.9 | 1.68 | 5.134 | 8 | candidate |
| 16.2268 d | 287 | 1.3 | 5.098 | 14 | alias |
| 0.5601571 d | 105.9 | 0.333 | 4.991 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

