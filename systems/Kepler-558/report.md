# Kepler-558

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164730843 | 6 | 2 min | 102,766 | 2459391 to 2460533 |
| Kepler | kplr007098355 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-558 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.07) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | 32 | 11.9 | 0.02729 +0.00054 −0.00058 | 89.76 +0.16 −0.22 | 0.192 +0.162 −0.129 | 45.64 +1.21 −1.95 | 4.869 +0.101 −0.085 | 745 +30 −32 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.07; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 32 times over 3.8 yr; T0 2455612.720179 ± 0.001470, P 29.00797211 ± 9.1e-5 d; χ²ᵣ 0.5571, scatter 10.73 min (median error 11.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16280 ± 17300 ms/yr (ΔBIC 2.584).

![O − C of Kepler-558 b](figures/Kepler-558_b_oc.svg)

**Velocities:** no velocities.

![Kepler-558 b folded, Kepler](figures/Kepler-558_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-558 b subtracted; 102,335 points over 1142.48 d, white noise 19550 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.82522 d | 10150 | 2.11 | 5.983 | 3 | candidate |
| 90.07962 d | 9975 | 3.23 | 5.921 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 21.6271 d | 6349 | 2.55 | 5.784 | 7 | alias |
| 5.504729 d | 4819 | 0.995 | 5.683 | 27 | candidate |
| 14.03071 d | 4627 | 2.71 | 5.667 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-558 b subtracted; 49,983 points over 1426.41 d, white noise 299.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.43912 d | 317.4 | 1.74 | 5.732 | 11 | candidate (odd/even depths differ by 3.7σ (531 and 121 ppm): an eclipsing binary at 178.8782 d?) |
| 6.386137 d | 155.1 | 0.506 | 5.73 | 0 |  (0 transits with data) |
| 71.44599 d | 305.9 | 1.33 | 5.6 | 11 | candidate |
| 13.85077 d | 135.7 | 1.15 | 5.215 | 24 | candidate |
| 25.69017 d | 160.1 | 1.47 | 4.967 | 38 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

