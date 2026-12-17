# Kepler-501

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169176340 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr006383785 | 17 | 29 min, 59 s | 256,735 | 2454965 to 2456415 |

## Kepler-501 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 202 | 194 | 6.33 | 0.03592 +0.00097 −0.00109 | 87.70 +1.24 −0.84 | 0.536 +0.118 −0.256 | 13.31 +1.79 −1.36 | 2.869 +0.042 −0.033 | 1290 +71 −77 | ok, 194 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 194 times over 4.0 yr; T0 2455699.203390 ± 0.000302, P 5.64068237 ± 4.3e-6 d; χ²ᵣ 1.042, scatter 6.706 min (median error 6.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 263.6 ± 716 ms/yr (ΔBIC 5.127).

![O − C of Kepler-501 b](figures/Kepler-501_b_oc.svg)

**Velocities:** no velocities.

![Kepler-501 b folded, Kepler](figures/Kepler-501_b_kepler_fold.svg)

## Kepler-501 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 303 | folded (SNR 17.4) | — | 0.01175 +0.00047 −0.00044 | 88.06 +1.26 −1.46 | 0.328 +0.188 −0.213 | 9.51 +0.63 −0.84 | 2.761 +0.133 −0.088 | 138 +11 −10 | ok, 308 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 347 transits folded at one period: T0 2455690.54005 ± 0.00246, P 3.6227641 ± 0.0000213 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-501 c folded, Kepler](figures/Kepler-501_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-501 b, Kepler-501 c subtracted; 36,398 points over 52.654 d, white noise 24400 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7470558 d | 2371 | 2.21 | 5.609 | 69 | candidate |
| 5.331883 d | 13170 | 0.479 | 5.498 | 9 | unstable |
| 3.305941 d | 10740 | 0.382 | 5.336 | 16 | candidate |
| 1.184681 d | 3770 | 1.08 | 5.258 | 45 | candidate |
| 1.025075 d | 3045 | 1.5 | 5.058 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-501 b, Kepler-501 c subtracted; 256,071 points over 1450.04 d, white noise 311 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.249332 d | 146.9 | 0.906 | 6.45 | 14 | candidate |
| 72.15959 d | 166.4 | 5.19 | 6.032 | 15 | candidate |
| 0.9095837 d | 68.62 | 0.272 | 5.322 | 154 | alias |
| 3.070573 d | 55.23 | 1.36 | 5.216 | 294 | alias |
| 1.127658 d | 53.4 | 0.532 | 5.186 | 126 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

