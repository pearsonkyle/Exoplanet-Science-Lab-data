# Kepler-284

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275486985 | 1 | 2 min | 18,137 | 2460533 to 2460559 |
| Kepler | kplr010538176 | 15 | 29 min, 59 s | 137,171 | 2455003 to 2456424 |

## Kepler-284 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 23) | — | 0.02602 +0.00079 −0.00085 | 88.75 +0.22 −0.21 | 0.587 +0.064 −0.080 | 27.03 +1.51 −1.39 | 3.026 +0.091 −0.108 | 677 +42 −43 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455716.43372 ± 0.00245, P 12.6990485 ± 0.0000757 d, 630 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-284 b folded, Kepler](figures/Kepler-284_b_kepler_fold.svg)

## Kepler-284 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 19.1) | — | 0.02480 +0.00081 −0.00077 | 89.76 +0.16 −0.16 | 0.234 +0.147 −0.153 | 54.98 +2.07 −2.24 | 5.156 +0.168 −0.147 | 615 +41 −38 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455697.55616 ± 0.00439, P 37.5143799 ± 0.000401 d, 644 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-284 c folded, Kepler](figures/Kepler-284_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-284 b, Kepler-284 c subtracted; 18,060 points over 25.8108 d, white noise 35790 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.174628 d | 15320 | 0.422 | 5.886 | 19 | alias |
| 0.5874277 d | 11460 | 0.341 | 5.816 | 41 | candidate |
| 2.576862 d | 24510 | 0.457 | 5.518 | 6 | candidate |
| 11.17759 d | 28200 | 0.708 | 5.445 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 0.5762485 d | 5017 | 1.48 | 5.371 | 44 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-284 b, Kepler-284 c subtracted; 136,783 points over 1421.2 d, white noise 536 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.107059 d | 282.5 | 0.37 | 5.859 | 12 | alias |
| 7.871912 d | 280.1 | 0.524 | 5.611 | 7 | alias |
| 52.60151 d | 434.6 | 1.51 | 5.529 | 18 | candidate |
| 11.91998 d | 219.5 | 1.13 | 5.312 | 36 | unstable |
| 7.953932 d | 210 | 0.807 | 5.208 | 6 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

