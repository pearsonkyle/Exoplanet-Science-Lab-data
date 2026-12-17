# Kepler-669

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26541079 | 2 | 2 min | 33,402 | 2460507 to 2460559 |
| Kepler | kplr011403044 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-669 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 324 | 273 | 9.05 | 0.03720 +0.00079 −0.00092 | 86.30 +1.26 −0.89 | 0.558 +0.085 −0.155 | 8.65 +0.84 −0.61 | 3.196 +0.040 −0.045 | 1384 +59 −68 | ok, 273 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 273 times over 3.9 yr; T0 2455708.220631 ± 0.000396, P 4.12554429 ± 3.9e-6 d; χ²ᵣ 1.183, scatter 10.17 min (median error 9.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1084 ± 688 ms/yr (ΔBIC 2.674).

![O − C of Kepler-669 b](figures/Kepler-669_b_oc.svg)

**Velocities:** no velocities.

![Kepler-669 b folded, Kepler](figures/Kepler-669_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-669 b subtracted; 33,237 points over 52.654 d, white noise 33190 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7461075 d | 9683 | 1.5 | 6.843 | 65 | alias |
| 0.5593516 d | 7676 | 1.63 | 6.509 | 85 | alias |
| 1.119352 d | 9798 | 1.6 | 5.868 | 44 | alias |
| 0.9328426 d | 8366 | 1.44 | 5.174 | 51 | candidate |
| 1.492351 d | 10300 | 1.41 | 5.06 | 33 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-669 b subtracted; 62,950 points over 1421.2 d, white noise 433.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.0291 d | 322.9 | 1.59 | 5.542 | 21 | candidate |
| 2.642829 d | 81.15 | 0.851 | 4.83 | 0 |  (0 transits with data) |
| 1.2077 d | 69.44 | 0.515 | 4.764 | 0 |  (0 transits with data) |
| 2.166875 d | 70.33 | 0.901 | 4.742 | 0 |  (0 transits with data) |
| 1.329375 d | 61.11 | 0.709 | 4.681 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

