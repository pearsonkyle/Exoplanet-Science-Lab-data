# Kepler-1069

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659970 | 11 | 30 min, 2 min | 153,127 | 2458683 to 2460559 |
| Kepler | kplr010663396 | 9 | 29 min | 33,308 | 2454965 to 2456424 |

## Kepler-1069 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 27 | 19.5 | 0.01656 +0.00019 −0.00020 | 89.93 +0.05 −0.07 | 0.023 +0.023 −0.016 | 19.53 +0.04 −0.03 | 9.501 +0.015 −0.022 | 274 +6 −7 | ok, not converged, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 27 times over 3.9 yr; T0 2455796.965241 ± 0.003420, P 23.89875220 ± 2.4e-4 d; χ²ᵣ 2.014, scatter 27.51 min (median error 19.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1492 ± 38300 ms/yr (ΔBIC 3.293).

![O − C of Kepler-1069 b](figures/Kepler-1069_b_oc.svg)

![Kepler-1069 b folded, Kepler](figures/Kepler-1069_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1069 b subtracted; 152,150 points over 1875.84 d, white noise 4819 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.39649 d | 2137 | 6.35 | 8.496 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 93.55452 d | 4978 | 1.95 | 8.388 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 68.00075 d | 2120 | 7.5 | 7.78 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 95.24035 d | 4306 | 2.52 | 7.562 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 83.70709 d | 3328 | 2.13 | 7.427 | 3 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 21, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (2558 and 6434 ppm): an eclipsing binary at 167.4142 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1069 b subtracted; 33,066 points over 1459.45 d, white noise 118.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.8658 d | 65.69 | 1.9 | 5.798 | 35 | candidate |
| 89.61336 d | 114.9 | 2.66 | 5.71 | 8 | candidate |
| 97.17412 d | 103.4 | 3.67 | 5.677 | 7 | candidate |
| 18.31974 d | 60.76 | 1.7 | 5.115 | 35 | candidate |
| 24.71803 d | 78.57 | 1.27 | 4.904 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

