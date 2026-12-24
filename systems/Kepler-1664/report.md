# Kepler-1664

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399860388 | 10 | 30 min, 10 min, 2 min | 96,092 | 2458683 to 2460559 |
| Kepler | kplr011394027 | 15 | 29 min | 51,970 | 2454954 to 2456424 |

## Kepler-1664 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | 68 | 6.94 | 0.02657 +0.00104 −0.00107 | 87.83 +0.44 −0.35 | 0.891 +0.028 −0.050 | 23.53 +4.37 −2.68 | 2.368 +0.083 −0.070 | 706 +57 −56 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 68 times over 4.0 yr; T0 2455679.635875 ± 0.000584, P 14.38682649 ± 2.0e-5 d; χ²ᵣ 0.9151, scatter 6.914 min (median error 6.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3064 ± 3350 ms/yr (ΔBIC 3.385).

![O − C of Kepler-1664 b](figures/Kepler-1664_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1664 b folded, Kepler](figures/Kepler-1664_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1664 b subtracted; 95,551 points over 1875.84 d, white noise 5680 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.28445 d | 28550 | 0.455 | 12.06 | 0 |  (0 transits with data) |
| 89.21342 d | 7555 | 2.77 | 7.396 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 64.65033 d | 5309 | 2.81 | 7.223 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 96.97914 d | 6503 | 2.8 | 7.207 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 84.27631 d | 4158 | 3.91 | 6.744 | 2 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1664 b subtracted; 51,778 points over 1470.42 d, white noise 143.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.627834 d | 43.66 | 0.704 | 5.548 | 0 |  (0 transits with data) |
| 8.395374 d | 43.87 | 1.46 | 5.248 | 120 | candidate |
| 2.622653 d | 24.88 | 1.37 | 5.146 | 309 | candidate |
| 6.994772 d | 33.68 | 1.9 | 5.086 | 154 | candidate |
| 1.858002 d | 24.38 | 0.969 | 5.041 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
