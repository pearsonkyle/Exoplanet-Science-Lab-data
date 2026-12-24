# Kepler-1786

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137687477 | 1 | 2 min | 18,020 | 2460313 to 2460340 |
| Kepler | kplr003448130 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1786 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 18 | 15.8 | 0.02459 +0.00099 −0.00079 | 89.48 +0.32 −0.29 | 0.538 +0.168 −0.302 | 59.46 +8.80 −9.37 | 8.804 +0.169 −0.140 | 605 +50 −38 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.9 yr; T0 2455526.893614 ± 0.003500, P 78.54630740 ± 8.1e-4 d; χ²ᵣ 2.259, scatter 26.95 min (median error 15.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): 53470 ± 117000 ms/yr (ΔBIC 2.421).

![O − C of Kepler-1786 b](figures/Kepler-1786_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1786 b folded, Kepler](figures/Kepler-1786_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1786 b subtracted; 17,905 points over 26.665 d, white noise 14360 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 2.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5132605 d | 4925 | 2.04 | 10.29 | 50 | variability |
| 1.027255 d | 5623 | 1.97 | 7.93 | 24 | alias |
| 1.539314 d | 5720 | 2.06 | 6.834 | 17 | alias |
| 5.131694 d | 10130 | 1.26 | 6.3 | 5 | candidate |
| 0.7695754 d | 3388 | 2.25 | 6.098 | 32 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1786 b subtracted; 64,604 points over 1459.45 d, white noise 255 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7702523 d | 26.24 | 1.08 | 5.508 | 317 | candidate |
| 24.81529 d | 78.15 | 3.63 | 5.237 | 53 | candidate |
| 22.61269 d | 72.03 | 3.82 | 5.141 | 58 | candidate |
| 12.70613 d | 57.87 | 3.16 | 5.125 | 107 | candidate |
| 1.797264 d | 31.77 | 1.52 | 5.112 | 719 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
