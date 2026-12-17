# Kepler-660

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158662352 | 3 | 2 min | 45,800 | 2460480 to 2460559 |
| Kepler | kplr010526549 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-660 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 144 | 122 | 9.91 | 0.03266 +0.00043 −0.00047 | 89.73 +0.18 −0.27 | 0.106 +0.101 −0.072 | 22.21 +0.37 −0.43 | 3.266 +0.049 −0.047 | 1066 +28 −30 | ok, 122 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 122 times over 3.9 yr; T0 2455683.229607 ± 0.000840, P 9.27357104 ± 1.9e-5 d; χ²ᵣ 1.93, scatter 14.37 min (median error 9.91 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -21490 ± 3130 ms/yr (ΔBIC -86.16).

![O − C of Kepler-660 b](figures/Kepler-660_b_oc.svg)

**Velocities:** no velocities.

![Kepler-660 b folded, Kepler](figures/Kepler-660_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-660 b subtracted; 45,532 points over 79.318 d, white noise 23160 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.739212 d | 11480 | 0.586 | 6.101 | 12 | candidate |
| 12.13973 d | 12160 | 0.815 | 5.774 | 7 | candidate |
| 9.349456 d | 18210 | 0.311 | 5.75 | 8 | residue |
| 3.113111 d | 9334 | 0.445 | 5.424 | 19 | alias |
| 0.9681529 d | 5304 | 0.357 | 5.145 | 66 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-660 b subtracted; 64,597 points over 1459.45 d, white noise 391.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.411987 d | 109.6 | 0.598 | 5.393 | 0 |  (0 transits with data) |
| 2.695721 d | 100 | 0.536 | 5.285 | 0 |  (0 transits with data) |
| 2.868362 d | 137.3 | 0.303 | 5.254 | 0 |  (0 transits with data) |
| 2.433742 d | 99.52 | 0.477 | 5.206 | 0 |  (0 transits with data) |
| 5.076694 d | 118.1 | 0.664 | 5.077 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

