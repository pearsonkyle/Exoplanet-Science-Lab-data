# Kepler-536

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28234096 | 11 | 30 min, 10 min, 3 min, 2 min | 110,034 | 2458683 to 2460584 |
| Kepler | kplr011624249 | 17 | 29 min, 59 s | 91,078 | 2454965 to 2456424 |

## Kepler-536 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 151 | folded (SNR 8.74) | — | 0.02980 +0.00265 −0.00261 | 86.26 +2.44 −2.19 | 0.454 +0.218 −0.292 | 6.91 +0.64 −0.63 | 1.852 +0.199 −0.256 | 888 +165 −148 | ok, 123 windows |
| Kepler | 706 | 697 | 4.2 | 0.03161 +0.00075 −0.00043 | 86.97 +1.96 −1.86 | 0.366 +0.168 −0.228 | 6.91 +0.43 −0.59 | 1.957 +0.017 −0.017 | 999 +48 −27 | ok, not converged, 697 windows |

TESS: too shallow to time transit by transit; all 167 transits folded at one period: T0 2459633.35915 ± 0.00227, P 1.8270684 ± 0.00000756 d, 965 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 697 times over 4.0 yr; T0 2455703.298288 ± 0.000111, P 1.82708184 ± 4.9e-7 d; χ²ᵣ 1.034, scatter 4.572 min (median error 4.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2.259 ± 81.6 ms/yr (ΔBIC 6.546).

![O − C of Kepler-536 b](figures/Kepler-536_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-536 b folded, TESS](figures/Kepler-536_b_tess_fold.svg)

![Kepler-536 b folded, Kepler](figures/Kepler-536_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-536 b subtracted; 109,473 points over 1900.97 d, white noise 6410 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.22383 d | 422100 | 0.289 | 75.35 | 0 | alias (0 transits with data) |
| 60.14922 d | 422100 | 0.289 | 75.35 | 0 | alias (0 transits with data) |
| 79.52815 d | 422300 | 0.289 | 75.32 | 0 | threshold (0 transits with data) |
| 59.04932 d | 422500 | 0.289 | 75.31 | 0 | alias (0 transits with data) |
| 98.42589 d | 184000 | 0.289 | 51.6 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-536 b subtracted; 90,818 points over 1459.45 d, white noise 186.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.09733 d | 111.9 | 1.62 | 6.163 | 40 | alias |
| 5.690225 d | 61.98 | 0.912 | 6.068 | 4 | candidate |
| 5.854866 d | 60.47 | 0.884 | 5.788 | 3 | alias |
| 1.150672 d | 40.52 | 0.371 | 5.641 | 17 | alias |
| 1.308713 d | 31.28 | 0.56 | 5.004 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

