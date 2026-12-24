# Kepler-1771

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26583944 | 9 | 30 min, 10 min, 2 min | 80,901 | 2458683 to 2460559 |
| Kepler | kplr011297236 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1771 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 9.44 | 0.02278 +0.00052 −0.00049 | 89.82 +0.13 −0.15 | 0.279 +0.184 −0.190 | 86.78 +3.38 −6.41 | 7.669 +0.113 −0.100 | 519 +24 −22 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.9 yr; T0 2455776.267679 ± 0.002460, P 88.64406331 ± 4.9e-4 d; χ²ᵣ 2.439, scatter 17.23 min (median error 9.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): 50420 ± 77600 ms/yr (ΔBIC 1.744).

![O − C of Kepler-1771 b](figures/Kepler-1771_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1771 b folded, Kepler](figures/Kepler-1771_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1771 b subtracted; 80,455 points over 1875.84 d, white noise 5834 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.24709 d | 92300 | 0.447 | 18.6 | 0 | unstable (0 transits with data) |
| 93.98485 d | 78790 | 0.485 | 18.28 | 0 |  (0 transits with data) |
| 74.89499 d | 83000 | 0.447 | 18.15 | 0 |  (0 transits with data) |
| 85.02436 d | 57450 | 0.288 | 15.54 | 0 |  (0 transits with data) |
| 43.80414 d | 53010 | 0.262 | 14.95 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1771 b subtracted; 64,586 points over 1459.41 d, white noise 146.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.28851 d | 154.3 | 1.52 | 7.006 | 19 | candidate |
| 35.72567 d | 108.6 | 1.32 | 6.273 | 23 | alias |
| 8.011882 d | 56.74 | 0.941 | 6.004 | 0 |  (0 transits with data) |
| 48.91755 d | 102 | 1.72 | 5.939 | 27 | candidate |
| 67.1237 d | 84.85 | 3.24 | 5.854 | 20 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
