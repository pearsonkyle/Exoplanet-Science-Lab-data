# Kepler-1060

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120691237 | 2 | 2 min | 34,294 | 2460480 to 2460533 |
| Kepler | kplr004544907 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1060 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 26 | 26.6 | 0.02171 +0.00042 −0.00043 | 89.80 +0.14 −0.23 | 0.135 +0.151 −0.094 | 39.37 +0.87 −1.30 | 9.160 +0.163 −0.139 | 471 +18 −19 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 26 times over 3.9 yr; T0 2455767.592051 ± 0.003200, P 46.87814485 ± 3.9e-4 d; χ²ᵣ 0.9912, scatter 30.32 min (median error 26.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -21680 ± 58900 ms/yr (ΔBIC 3.123).

![O − C of Kepler-1060 b](figures/Kepler-1060_b_oc.svg)

![Kepler-1060 b folded, Kepler](figures/Kepler-1060_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1060 b subtracted; 34,100 points over 53.2487 d, white noise 16380 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.610457 d | 18040 | 0.375 | 6.666 | 5 | candidate (single event: one transit carries 61% of the SNR²) |
| 12.7392 d | 6012 | 2.59 | 5.631 | 4 | candidate |
| 13.18338 d | 5796 | 3.35 | 5.396 | 3 | candidate |
| 14.36859 d | 8774 | 1.19 | 5.335 | 4 | alias |
| 9.325976 d | 3907 | 3.27 | 5.07 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1060 b subtracted; 64,529 points over 1459.37 d, white noise 285.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.719177 d | 85.84 | 0.646 | 5.809 | 0 |  (0 transits with data) |
| 19.6358 d | 162.4 | 0.865 | 5.681 | 0 |  (0 transits with data) |
| 5.886928 d | 74.31 | 1.18 | 5.362 | 94 | candidate |
| 5.037032 d | 67.5 | 1.22 | 5.316 | 119 | candidate |
| 17.43785 d | 99.09 | 1.84 | 5.146 | 75 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

