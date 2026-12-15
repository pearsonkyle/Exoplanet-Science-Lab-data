# Kepler-1652

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27187450 | 3 | 2 min | 49,643 | 2460507 to 2460584 |
| Kepler | kplr011768142 | 17 | 29 min, 59 s | 98,727 | 2454965 to 2456424 |

## Kepler-1652 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 12.5) | — | 0.02588 +0.00123 −0.00109 | 89.85 +0.10 −0.14 | 0.240 +0.200 −0.155 | 87.45 +5.79 −4.75 | 3.299 +0.126 −0.282 | 670 +65 −55 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455696.85487 ± 0.00266, P 38.0972654 ± 0.00024 d, 650 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1652 b folded, Kepler](figures/Kepler-1652_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1652 b subtracted; 49,393 points over 77.7828 d, white noise 29940 ppm; periods 0.5 to 38.891 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.56686 d | 16520 | 2.4 | 6.08 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 4.745156 d | 10220 | 0.62 | 5.517 | 16 | candidate |
| 5.346023 d | 6436 | 1.78 | 5.346 | 13 | candidate |
| 1.186241 d | 7962 | 0.248 | 5.339 | 61 | candidate |
| 0.6058725 d | 6540 | 0.2 | 5.337 | 113 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1652 b subtracted; 98,336 points over 1459.46 d, white noise 686.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.53432 d | 451.7 | 1 | 5.653 | 2 | alias |
| 22.14924 d | 479.5 | 0.716 | 5.619 | 2 | alias |
| 7.530987 d | 324.4 | 0.5 | 5.46 | 3 | candidate |
| 1.27449 d | 132.8 | 0.508 | 5.437 | 21 | candidate |
| 0.520241 d | 148.2 | 0.161 | 5.384 | 51 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

