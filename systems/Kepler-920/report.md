# Kepler-920

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267570317 | 4 | 2 min | 62,120 | 2460340 to 2460559 |
| Kepler | kplr011337372 | 11 | 29 min | 41,675 | 2455185 to 2456424 |

## Kepler-920 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 33.3) | — | 0.02413 +0.00048 −0.00045 | 89.41 +0.42 −0.50 | 0.160 +0.131 −0.113 | 15.63 +0.33 −0.45 | 3.220 +0.050 −0.051 | 582 +24 −21 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455805.12192 ± 0.0027, P 6.5319354 ± 0.0000493 d, 611 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-920 b folded, Kepler](figures/Kepler-920_b_kepler_fold.svg)

## Kepler-920 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 10.5 | 0.03815 +0.00082 −0.00082 | 89.90 +0.06 −0.08 | 0.164 +0.127 −0.107 | 96.97 +2.29 −2.47 | 8.099 +0.162 −0.137 | 1455 +63 −62 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 2.5 yr; T0 2455856.007619 ± 0.002570, P 100.82798319 ± 8.1e-4 d; χ²ᵣ 0.2734, scatter 4.487 min (median error 10.5 min). No flag.

Period change (not significant): 51620 ± 202000 ms/yr (ΔBIC 2.014).

![O − C of Kepler-920 c](figures/Kepler-920_c_oc.svg)

**Velocities:** no velocities.

![Kepler-920 c folded, Kepler](figures/Kepler-920_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-920 b, Kepler-920 c subtracted; 61,755 points over 219.425 d, white noise 26260 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.50269 d | 13950 | 1.5 | 6.214 | 4 | candidate |
| 13.60216 d | 13230 | 1.13 | 5.38 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 9.578268 d | 9346 | 1.1 | 5.301 | 9 | candidate |
| 37.83045 d | 15420 | 1.24 | 5.294 | 3 | candidate |
| 12.96597 d | 8671 | 1.88 | 4.963 | 5 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-920 b, Kepler-920 c subtracted; 41,543 points over 1238.54 d, white noise 452.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.362807 d | 234 | 0.498 | 5.725 | 0 |  (0 transits with data) |
| 1.644407 d | 158.2 | 0.337 | 5.685 | 0 |  (0 transits with data) |
| 1.076823 d | 117.1 | 0.38 | 5.556 | 0 |  (0 transits with data) |
| 2.512519 d | 91.72 | 1.4 | 5.446 | 275 | candidate |
| 15.47575 d | 121.6 | 4.34 | 5.277 | 59 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

