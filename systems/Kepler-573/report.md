# Kepler-573

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416266820 | 7 | 2 min | 113,898 | 2460313 to 2460584 |
| Kepler | kplr012404305 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-573 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | 62 | 9 | 0.02556 +0.00036 −0.00035 | 89.32 +0.26 −0.19 | 0.376 +0.084 −0.137 | 31.76 +1.41 −1.29 | 5.092 +0.053 −0.051 | 653 +19 −18 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 62 times over 3.9 yr; T0 2455667.995569 ± 0.000968, P 22.18329610 ± 5.2e-5 d; χ²ᵣ 1.458, scatter 12.19 min (median error 9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3945 ± 8480 ms/yr (ΔBIC 3.812).

![O − C of Kepler-573 b](figures/Kepler-573_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-573 b folded, Kepler](figures/Kepler-573_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-573 b subtracted; 113,241 points over 271.471 d, white noise 9507 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.200327 d | 3112 | 0.248 | 6.595 | 71 | candidate |
| 18.67984 d | 2026 | 4.56 | 6.403 | 9 | candidate |
| 3.548373 d | 2769 | 0.422 | 6.178 | 46 | candidate |
| 58.95551 d | 5894 | 1.42 | 6.131 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 37.96576 d | 4745 | 1.7 | 6.112 | 4 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-573 b subtracted; 64,569 points over 1459.45 d, white noise 229.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.043584 d | 89.06 | 0.583 | 6.128 | 0 |  (0 transits with data) |
| 14.80991 d | 111.6 | 0.798 | 5.181 | 0 |  (0 transits with data) |
| 5.834049 d | 58.66 | 1.12 | 5.163 | 55 | candidate |
| 2.30252 d | 61.54 | 0.397 | 5.124 | 0 |  (0 transits with data) |
| 1.593996 d | 44.88 | 0.501 | 5.097 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

