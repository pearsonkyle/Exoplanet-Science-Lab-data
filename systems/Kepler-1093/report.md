# Kepler-1093

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120420344 | 7 | 30 min, 2 min | 106,502 | 2458683 to 2460533 |
| Kepler | kplr006105462 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1093 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 22.4) | — | 0.01341 +0.00051 −0.00038 | 89.29 +0.47 −0.60 | 0.369 +0.225 −0.237 | 29.63 +2.07 −3.70 | 6.085 +0.142 −0.155 | 180 +14 −10 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455669.44470 ± 0.00537, P 25.0823912 ± 0.000327 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1093 b folded, Kepler](figures/Kepler-1093_b_kepler_fold.svg)

## Kepler-1093 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.67) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 11 | 27.5 | 0.01554 +0.00051 −0.00046 | 89.75 +0.18 −0.26 | 0.278 +0.226 −0.191 | 61.92 +2.95 −5.76 | 10.734 +0.265 −0.252 | 241 +16 −14 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.67; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.7 yr; T0 2455624.211497 ± 0.006790, P 89.72185222 ± 1.2e-3 d; χ²ᵣ 1.424, scatter 49.46 min (median error 27.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 57420 ± 235000 ms/yr (ΔBIC 2.313).

![O − C of Kepler-1093 c](figures/Kepler-1093_c_oc.svg)

![Kepler-1093 c folded, Kepler](figures/Kepler-1093_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1093 b, Kepler-1093 c subtracted; 106,058 points over 1849.77 d, white noise 9940 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.14219 d | 4314 | 1.72 | 6.822 | 7 | unstable |
| 94.51797 d | 5634 | 2.22 | 6.397 | 3 | unstable |
| 48.01122 d | 3762 | 2.62 | 6.305 | 5 | candidate |
| 18.53658 d | 4026 | 1.16 | 6.174 | 9 | candidate |
| 54.18391 d | 6312 | 2.03 | 6.124 | 2 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1093 b, Kepler-1093 c subtracted; 49,974 points over 1426.41 d, white noise 153.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.952323 d | 20.58 | 2.07 | 5.61 | 525 | candidate |
| 42.778 d | 92.42 | 2.01 | 5.52 | 26 | alias |
| 2.462424 d | 62.97 | 0.246 | 5.253 | 0 |  (0 transits with data) |
| 5.857191 d | 53.26 | 0.802 | 5.172 | 0 |  (0 transits with data) |
| 7.778945 d | 57.76 | 0.868 | 5.163 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

