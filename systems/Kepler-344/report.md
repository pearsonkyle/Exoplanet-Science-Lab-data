# Kepler-344

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009650808 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-344 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 64 | folded (SNR 24.7) | — | 0.02689 +0.00074 −0.00081 | 88.74 +0.10 −0.09 | 0.804 +0.022 −0.027 | 36.67 +1.87 −1.70 | 2.918 +0.092 −0.073 | 723 +40 −43 | ok, 58 windows |

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455690.84763 ± 0.00238, P 21.9639740 ± 0.000124 d, 598 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-344 b folded, Kepler](figures/Kepler-344_b_kepler_fold.svg)

## Kepler-344 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 9 | 15.1 | 0.02934 +0.00088 −0.00092 | 89.76 +0.06 −0.05 | 0.494 +0.076 −0.113 | 119.11 +6.05 −6.27 | 7.285 +0.205 −0.181 | 861 +52 −53 | ok, 9 windows |

**All missions on one line:** 9 times over 3.1 yr; T0 2455550.842435 ± 0.007090, P 125.60280251 ± 2.2e-3 d; χ²ᵣ 4.384, scatter 23.89 min (median error 15.1 min). Flags: excess scatter.

Period change (not significant): 998800 ± 477000 ms/yr (ΔBIC -17.04).

![O − C of Kepler-344 c](figures/Kepler-344_c_oc.svg)

**Velocities:** no velocities.

![Kepler-344 c folded, Kepler](figures/Kepler-344_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-344 b, Kepler-344 c subtracted; 64,596 points over 1459.45 d, white noise 407.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.12223 d | 134.6 | 0.765 | 5.459 | 0 |  (0 transits with data) |
| 10.19959 d | 136.4 | 1.16 | 5.28 | 46 | candidate |
| 1.749159 d | 62.15 | 0.862 | 5.009 | 0 |  (0 transits with data) |
| 3.399844 d | 100.1 | 0.636 | 4.987 | 0 |  (0 transits with data) |
| 3.810385 d | 94.14 | 0.77 | 4.887 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

