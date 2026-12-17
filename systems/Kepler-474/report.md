# Kepler-474

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63210391 | 10 | 30 min, 10 min, 2 min | 91,359 | 2458683 to 2460559 |
| Kepler | kplr008030148 | 25 | 29 min, 59 s | 600,874 | 2454954 to 2456424 |

## Kepler-474 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 5.45) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | 212 | 5.96 | 0.02562 +0.00030 −0.00030 | 86.26 +0.57 −0.55 | 0.534 +0.053 −0.062 | 8.19 +0.34 −0.34 | 4.641 +0.030 −0.025 | 656 +15 −15 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.45; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 67 windows (the model integrates over the longer exposure).

Kepler fit: 106 of 212 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 212 times over 4.0 yr; T0 2455621.393035 ± 0.000266, P 5.66066418 ± 3.8e-6 d; χ²ᵣ 1.101, scatter 6.863 min (median error 5.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): -178.5 ± 693 ms/yr (ΔBIC 5.283).

![O − C of Kepler-474 b](figures/Kepler-474_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-474 b folded, Kepler](figures/Kepler-474_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-474 b subtracted; 90,922 points over 1875.84 d, white noise 4561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.37541 d | 62680 | 0.3 | 18.69 | 0 |  (0 transits with data) |
| 68.89608 d | 61900 | 0.3 | 18.3 | 0 |  (0 transits with data) |
| 98.29003 d | 58320 | 0.331 | 17.51 | 0 |  (0 transits with data) |
| 85.3067 d | 29050 | 0.331 | 14.29 | 1 |  (1 transit with data) |
| 27.7451 d | 10460 | 0.299 | 8.74 | 4 | candidate (odd/even depths differ by 6.7σ (3453 and 19180 ppm): an eclipsing binary at 55.4902 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-474 b subtracted; 599,379 points over 1470.42 d, white noise 146.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.91563 d | 84.39 | 4.16 | 7.223 | 21 | threshold |
| 0.5784103 d | 7.988 | 4.35 | 7.108 | 2197 | alias |
| 0.7162107 d | 26.14 | 0.484 | 6.834 | 531 | alias (inconsistent depths: χ²/dof 1.3) |
| 1.043026 d | 13.2 | 2.69 | 6.798 | 1211 | alias |
| 2.31361 d | 23.03 | 1.74 | 6.36 | 539 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

