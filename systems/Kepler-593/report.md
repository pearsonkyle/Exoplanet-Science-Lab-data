# Kepler-593

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27391836 | 4 | 2 min | 66,130 | 2460313 to 2460559 |
| Kepler | kplr011090765 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-593 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 54 | 15.7 | 0.02351 +0.00040 −0.00042 | 89.71 +0.19 −0.27 | 0.154 +0.137 −0.100 | 30.33 +0.64 −0.88 | 5.377 +0.094 −0.082 | 553 +19 −20 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 54 times over 3.9 yr; T0 2455662.380621 ± 0.001300, P 21.21718943 ± 6.5e-5 d; χ²ᵣ 0.9844, scatter 15.21 min (median error 15.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 11100 ± 11600 ms/yr (ΔBIC 3.072).

![O − C of Kepler-593 b](figures/Kepler-593_b_oc.svg)

**Velocities:** no velocities.

![Kepler-593 b folded, Kepler](figures/Kepler-593_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-593 b subtracted; 65,748 points over 246.343 d, white noise 16860 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.042081 d | 1206 | 6.26 | 6.267 | 47 | candidate |
| 18.50384 d | 9438 | 0.832 | 5.949 | 5 | candidate |
| 49.37787 d | 12820 | 1.35 | 5.905 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 2.021111 d | 2054 | 1.93 | 5.749 | 47 | candidate |
| 1.01597 d | 2427 | 0.608 | 5.408 | 91 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-593 b subtracted; 64,571 points over 1459.45 d, white noise 245.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.21209 d | 86.19 | 0.929 | 5.777 | 0 |  (0 transits with data) |
| 45.53617 d | 145.9 | 1.89 | 5.607 | 29 | candidate |
| 15.19092 d | 82.72 | 1.75 | 5.346 | 88 | candidate |
| 11.08765 d | 84.38 | 1.28 | 5.318 | 74 | alias |
| 16.11729 d | 66.81 | 2.67 | 5.202 | 86 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

