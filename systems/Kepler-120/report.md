# Kepler-120

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121458707 | 4 | 2 min | 70,025 | 2460313 to 2460533 |
| Kepler | kplr004249725 | 24 | 29 min, 59 s | 535,425 | 2454965 to 2456424 |

## Kepler-120 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | 176 | 6.7 | 0.03235 +0.00026 −0.00028 | 89.85 +0.11 −0.13 | 0.048 +0.042 −0.036 | 18.43 +0.14 −0.09 | 2.696 +0.016 −0.018 | 1046 +17 −18 | ok, not converged, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 176 times over 4.0 yr; T0 2455685.280319 ± 0.000373, P 6.31250930 ± 6.2e-6 d; χ²ᵣ 1.339, scatter 8.416 min (median error 6.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -209.9 ± 946 ms/yr (ΔBIC 5.105).

![O − C of Kepler-120 b](figures/Kepler-120_b_oc.svg)

![Kepler-120 b folded, Kepler](figures/Kepler-120_b_kepler_fold.svg)

## Kepler-120 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 43.6) | — | 0.02468 +0.00037 −0.00036 | 89.87 +0.09 −0.13 | 0.071 +0.069 −0.049 | 30.76 +0.31 −0.38 | 3.242 +0.035 −0.030 | 609 +19 −18 | ok, not converged, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455693.05671 ± 0.00285, P 12.7945723 ± 0.0000864 d, 623 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![Kepler-120 c folded, Kepler](figures/Kepler-120_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-120 b, Kepler-120 c subtracted; 69,623 points over 220.276 d, white noise 15670 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.30587 d | 14450 | 0.994 | 5.873 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 4.895962 d | 7333 | 0.343 | 5.689 | 20 | candidate |
| 15.75671 d | 10960 | 0.761 | 5.561 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 14.50608 d | 11220 | 0.477 | 5.478 | 6 | candidate |
| 1.002816 d | 1624 | 1.22 | 5.216 | 95 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-120 b, Kepler-120 c subtracted; 533,841 points over 1459.46 d, white noise 314.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.555635 d | 73.7 | 0.583 | 6.371 | 219 | candidate |
| 5.85546 d | 139.3 | 0.547 | 6.008 | 58 | alias |
| 1.256491 d | 98.52 | 0.233 | 5.954 | 269 | alias |
| 2.677877 d | 63.83 | 1.13 | 5.807 | 209 | candidate |
| 3.75026 d | 104.4 | 0.579 | 5.77 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

