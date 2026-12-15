# Kepler-1789

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377730967 | 3 | 2 min | 49,570 | 2460313 to 2460533 |
| Kepler | kplr006342333 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1789 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 11 | 12.3 | 0.03015 +0.00087 −0.00083 | 89.50 +0.03 −0.03 | 0.804 +0.023 −0.028 | 91.58 +3.79 −3.28 | 4.316 +0.143 −0.153 | 909 +53 −49 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.5 yr; T0 2455637.249675 ± 0.002480, P 80.23206887 ± 4.6e-4 d; χ²ᵣ 0.5731, scatter 8.261 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -39780 ± 85000 ms/yr (ΔBIC 2.179).

![O − C of Kepler-1789 b](figures/Kepler-1789_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1789 b folded, Kepler](figures/Kepler-1789_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1789 b subtracted; 49,224 points over 220.278 d, white noise 12380 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.85681 d | 8537 | 0.885 | 6.085 | 4 | candidate |
| 15.64968 d | 7165 | 0.886 | 5.899 | 5 | candidate |
| 0.5200243 d | 2072 | 0.398 | 5.825 | 131 | candidate |
| 1.080871 d | 1378 | 1.71 | 5.592 | 64 | candidate |
| 16.15538 d | 6671 | 1.05 | 5.57 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1789 b subtracted; 50,000 points over 1426.41 d, white noise 266.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.226464 d | 104.7 | 0.565 | 6.627 | 0 |  (0 transits with data) |
| 9.008201 d | 134.6 | 0.862 | 6.194 | 0 |  (0 transits with data) |
| 66.65926 d | 285.6 | 1.32 | 5.991 | 11 | candidate |
| 54.61171 d | 238.3 | 1.23 | 5.746 | 10 | candidate |
| 33.32945 d | 216.8 | 1.05 | 5.657 | 4 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

