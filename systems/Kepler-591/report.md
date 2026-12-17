# Kepler-591

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010965008 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-591 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 11 | 7.29 | 0.03055 +0.00050 −0.00050 | 89.88 +0.08 −0.09 | 0.168 +0.124 −0.118 | 80.78 +1.56 −2.21 | 7.783 +0.097 −0.103 | 933 +31 −30 | ok, 11 windows |

**All missions on one line:** 11 times over 3.3 yr; T0 2455579.778178 ± 0.001720, P 81.16988430 ± 3.7e-4 d; χ²ᵣ 1.077, scatter 8.252 min (median error 7.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): 38310 ± 61500 ms/yr (ΔBIC 1.98).

![O − C of Kepler-591 b](figures/Kepler-591_b_oc.svg)

**Velocities:** no velocities.

![Kepler-591 b folded, Kepler](figures/Kepler-591_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-591 b subtracted; 51,310 points over 1459.45 d, white noise 241 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.17603 d | 182.1 | 1.08 | 5.962 | 13 | alias |
| 1.613945 d | 59.43 | 0.557 | 5.929 | 0 |  (0 transits with data) |
| 17.87761 d | 129.1 | 1.33 | 5.85 | 38 | candidate |
| 25.37906 d | 96.77 | 3.25 | 5.806 | 41 | candidate |
| 18.5167 d | 81.2 | 3.19 | 5.726 | 58 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

