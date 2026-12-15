# Kepler-1628

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123362984 | 4 | 2 min | 62,874 | 2459744 to 2460533 |
| Kepler | kplr007731281 | 4 | 29 min | 13,453 | 2456107 to 2456424 |

## Kepler-1628 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.69) | — | — | — | — | — | — | — | not run |
| Kepler | 3 | 3 | 4.38 | 0.09724 +0.00273 −0.00277 | 89.75 +0.09 −0.06 | 0.518 +0.093 −0.157 | 120.42 +10.01 −8.12 | 4.684 +0.124 −0.124 | 9455 +539 −530 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.4 yr; T0 2456277.771458 ± 0.002100, P 76.37790048 ± 2.4e-3 d; χ²ᵣ 1.669, scatter 3.238 min (median error 4.38 min). No flag.

![O − C of Kepler-1628 b](figures/Kepler-1628_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1628 b folded, Kepler](figures/Kepler-1628_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1628 b subtracted; 62,501 points over 789.134 d, white noise 74720 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.43905 d | 43120 | 0.704 | 6.336 | 6 | candidate |
| 3.119722 d | 10510 | 2.24 | 5.72 | 27 | candidate |
| 3.477203 d | 32700 | 0.239 | 5.651 | 27 | candidate |
| 15.20555 d | 25870 | 1.68 | 5.624 | 6 | alias |
| 8.65521 d | 39970 | 0.469 | 5.493 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1628 b subtracted; 13,419 points over 316.801 d, white noise 1233 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.517198 d | 846.7 | 0.584 | 5.744 | 0 |  (0 transits with data) |
| 54.43949 d | 2067 | 1.29 | 5.552 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 6.151594 d | 893.7 | 0.765 | 5.497 | 0 |  (0 transits with data) |
| 3.954013 d | 543.7 | 1.43 | 5.486 | 67 | candidate |
| 25.99348 d | 1252 | 1.73 | 5.481 | 11 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

