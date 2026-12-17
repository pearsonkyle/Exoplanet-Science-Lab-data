# Kepler-562

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159301821 | 3 | 2 min | 47,448 | 2460480 to 2460559 |
| Kepler | kplr009583881 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-562 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | 77 | 2.87 | 0.05092 +0.00065 −0.00061 | 89.11 +0.27 −0.20 | 0.421 +0.074 −0.113 | 26.99 +1.33 −1.12 | 4.908 +0.033 −0.034 | 2593 +67 −62 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 77 times over 3.9 yr; T0 2455717.804557 ± 0.000254, P 18.00932077 ± 1.1e-5 d; χ²ᵣ 1.243, scatter 3.847 min (median error 2.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): 818.5 ± 1890 ms/yr (ΔBIC 4.112).

![O − C of Kepler-562 b](figures/Kepler-562_b_oc.svg)

**Velocities:** no velocities.

![Kepler-562 b folded, Kepler](figures/Kepler-562_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-562 b subtracted; 47,181 points over 79.3181 d, white noise 17250 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.475378 d | 5249 | 0.335 | 5.668 | 46 | candidate |
| 39.05973 d | 12220 | 1.31 | 5.588 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 10.62532 d | 7147 | 1.23 | 5.268 | 7 | candidate |
| 0.9659088 d | 4294 | 0.291 | 5.235 | 68 | candidate |
| 10.30025 d | 7184 | 0.991 | 5.174 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-562 b subtracted; 64,567 points over 1459.45 d, white noise 269.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.760808 d | 106.3 | 0.556 | 5.274 | 0 |  (0 transits with data) |
| 4.635414 d | 74.37 | 0.758 | 5.145 | 0 |  (0 transits with data) |
| 7.30141 d | 82.18 | 0.959 | 5.107 | 0 |  (0 transits with data) |
| 9.448446 d | 89.61 | 1.04 | 5.076 | 14 | candidate |
| 4.893573 d | 46.89 | 1.89 | 4.984 | 272 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

