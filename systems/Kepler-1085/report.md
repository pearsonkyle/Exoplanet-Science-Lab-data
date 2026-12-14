# Kepler-1085

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009517393 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1085 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 4.04 | 0.05532 +0.00095 −0.00073 | 89.89 +0.07 −0.10 | 0.262 +0.197 −0.172 | 138.29 +4.52 −10.84 | 12.386 +0.149 −0.112 | 3061 +106 −80 | ok, 5 windows |

**All missions on one line:** 5 times over 2.4 yr; T0 2455592.370987 ± 0.001290, P 219.32113540 ± 8.9e-4 d; χ²ᵣ 0.4961, scatter 2.232 min (median error 4.04 min). No flag.

![O − C of Kepler-1085 b](figures/Kepler-1085_b_oc.svg)

![Kepler-1085 b folded, Kepler](figures/Kepler-1085_b_kepler_fold.svg)

## Kepler-1085 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 20 | 19 | 18.9 | 0.02764 +0.00128 −0.00098 | 89.52 +0.32 −0.27 | 0.485 +0.175 −0.300 | 57.95 +6.91 −7.87 | 6.790 +0.177 −0.151 | 764 +72 −53 | ok, 19 windows |

**All missions on one line:** 19 times over 3.6 yr; T0 2455695.421305 ± 0.004220, P 56.77721014 ± 6.3e-4 d; χ²ᵣ 2.274, scatter 27.77 min (median error 18.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): 74160 ± 113000 ms/yr (ΔBIC 1.959).

![O − C of Kepler-1085 c](figures/Kepler-1085_c_oc.svg)

![Kepler-1085 c folded, Kepler](figures/Kepler-1085_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1085 b, Kepler-1085 c subtracted; 64,578 points over 1459.45 d, white noise 370.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.95642 d | 178 | 1.5 | 5.813 | 59 | candidate |
| 14.06173 d | 159 | 1.21 | 5.813 | 38 | alias |
| 13.28534 d | 157.9 | 1.18 | 5.742 | 39 | candidate (odd/even depths differ by 3.0σ) |
| 2.612402 d | 88.74 | 0.589 | 5.177 | 0 |  (0 transits with data) |
| 19.46651 d | 145.8 | 1.59 | 5.078 | 67 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

