# Kepler-1780

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007289577 | 15 | 29 min | 56,080 | 2454965 to 2456424 |

## Kepler-1780 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 11 | 8.51 | 0.03814 +0.00136 −0.00124 | 89.52 +0.03 −0.03 | 0.895 +0.012 −0.013 | 105.95 +4.51 −4.58 | 4.159 +0.115 −0.120 | 1454 +106 −93 | ok, 11 windows |

**All missions on one line:** 11 times over 3.6 yr; T0 2455578.208728 ± 0.002090, P 109.44514852 ± 5.7e-4 d; χ²ᵣ 1.488, scatter 8.739 min (median error 8.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 47010 ± 98200 ms/yr (ΔBIC 2.057).

![O − C of Kepler-1780 b](figures/Kepler-1780_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1780 b folded, Kepler](figures/Kepler-1780_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1780 b subtracted; 55,865 points over 1459.45 d, white noise 315.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.34217 d | 307 | 2.06 | 6.272 | 13 | candidate |
| 44.80271 d | 156.6 | 3.46 | 5.969 | 26 | candidate |
| 71.93622 d | 257.9 | 1.72 | 5.888 | 18 | alias |
| 17.47728 d | 143.9 | 1.43 | 5.699 | 63 | candidate |
| 31.73407 d | 160.2 | 2.22 | 5.666 | 36 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

