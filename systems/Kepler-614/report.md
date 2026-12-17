# Kepler-614

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274017990 | 4 | 2 min | 70,190 | 2460313 to 2460559 |
| Kepler | kplr009607164 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-614 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | 62 | 10.3 | 0.02656 +0.00049 −0.00047 | 89.69 +0.21 −0.26 | 0.160 +0.129 −0.110 | 29.90 +0.63 −0.79 | 3.617 +0.067 −0.059 | 705 +26 −25 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 62 times over 4.0 yr; T0 2455594.071310 ± 0.000971, P 14.03492672 ± 3.2e-5 d; χ²ᵣ 1.199, scatter 12.71 min (median error 10.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 293.1 ± 5480 ms/yr (ΔBIC 4.124).

![O − C of Kepler-614 b](figures/Kepler-614_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-614 b folded, Kepler](figures/Kepler-614_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-614 b subtracted; 69,851 points over 246.344 d, white noise 15810 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.15208 d | 12420 | 0.811 | 6.741 | 4 | candidate |
| 13.07675 d | 8661 | 0.777 | 6.484 | 8 | unstable |
| 4.753915 d | 4402 | 0.837 | 5.759 | 23 | candidate |
| 9.840873 d | 5021 | 1.66 | 5.542 | 8 | candidate (single event: one transit carries 58% of the SNR²) |
| 6.153001 d | 5018 | 0.911 | 5.53 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-614 b subtracted; 51,557 points over 1459.45 d, white noise 270.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.90144 d | 204.7 | 1.59 | 5.311 | 19 | candidate |
| 3.873944 d | 90.26 | 0.506 | 4.983 | 0 |  (0 transits with data) |
| 3.335763 d | 91.55 | 0.406 | 4.883 | 0 |  (0 transits with data) |
| 2.603503 d | 69.67 | 0.483 | 4.571 | 0 |  (0 transits with data) |
| 57.1308 d | 202 | 1.27 | 4.427 | 8 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

