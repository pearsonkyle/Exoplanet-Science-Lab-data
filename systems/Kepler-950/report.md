# Kepler-950

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121461701 | 2 | 2 min | 32,758 | 2460480 to 2460533 |
| Kepler | kplr005864975 | 11 | 29 min | 40,381 | 2454965 to 2456424 |

## Kepler-950 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 10 | 2.77 | 0.08564 +0.00098 −0.00090 | 89.49 +0.04 −0.04 | 0.758 +0.024 −0.028 | 84.67 +3.95 −3.15 | 6.911 +0.093 −0.091 | 7334 +170 −153 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.8 yr; T0 2455754.330173 ± 0.000644, P 98.71804615 ± 1.5e-4 d; χ²ᵣ 0.3483, scatter 1.819 min (median error 2.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1110 ± 24700 ms/yr (ΔBIC 2.301).

![O − C of Kepler-950 b](figures/Kepler-950_b_oc.svg)

**Velocities:** no velocities.

![Kepler-950 b folded, Kepler](figures/Kepler-950_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-950 b subtracted; 32,525 points over 53.2489 d, white noise 54360 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.543436 d | 29180 | 0.654 | 5.395 | 7 | candidate (single event: one transit carries 52% of the SNR²) |
| 19.11293 d | 36100 | 0.964 | 5.355 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.151486 d | 13240 | 0.572 | 5.311 | 38 | candidate |
| 13.56493 d | 24450 | 2.05 | 5.258 | 3 | candidate |
| 18.50093 d | 17580 | 3.52 | 5.027 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-950 b subtracted; 40,231 points over 1459.45 d, white noise 480.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.48637 d | 432.8 | 1.73 | 5.293 | 12 | candidate |
| 70.56498 d | 448 | 1.45 | 5.264 | 13 | candidate |
| 80.41275 d | 520.9 | 1.39 | 5.097 | 8 | unstable |
| 76.87114 d | 334.7 | 2.57 | 4.801 | 12 | candidate |
| 88.50082 d | 699 | 0.926 | 4.776 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

