# Kepler-577

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 378085037 | 8 | 2 min | 147,702 | 2459391 to 2460559 |
| Kepler | kplr003966801 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-577 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 37 | 12.3 | 0.03109 +0.00072 −0.00074 | 89.63 +0.19 −0.14 | 0.314 +0.107 −0.161 | 48.76 +1.65 −1.89 | 3.948 +0.078 −0.071 | 966 +45 −46 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.8 yr; T0 2455612.793280 ± 0.001330, P 25.69582729 ± 7.8e-5 d; χ²ᵣ 0.898, scatter 11.55 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -17300 ± 14500 ms/yr (ΔBIC 2.192).

![O − C of Kepler-577 b](figures/Kepler-577_b_oc.svg)

**Velocities:** no velocities.

![Kepler-577 b folded, Kepler](figures/Kepler-577_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-577 b subtracted; 147,162 points over 1168.55 d, white noise 26750 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.18879 d | 10950 | 3 | 5.936 | 3 | candidate |
| 28.79682 d | 14310 | 1.2 | 5.871 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 22.20562 d | 5441 | 3.78 | 5.806 | 9 | candidate |
| 9.502684 d | 5586 | 1.3 | 5.536 | 22 | candidate |
| 3.828198 d | 4941 | 0.66 | 5.387 | 53 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-577 b subtracted; 51,666 points over 1459.45 d, white noise 406.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.439088 d | 250.1 | 0.491 | 5.955 | 0 |  (0 transits with data) |
| 10.25325 d | 232.7 | 0.613 | 5.949 | 0 |  (0 transits with data) |
| 14.35695 d | 215.5 | 1.03 | 5.924 | 7 | candidate |
| 6.344725 d | 178.7 | 0.667 | 5.879 | 0 |  (0 transits with data) |
| 11.63916 d | 193 | 0.881 | 5.524 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

