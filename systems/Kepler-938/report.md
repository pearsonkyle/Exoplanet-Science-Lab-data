# Kepler-938

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271253308 | 2 | 2 min | 34,218 | 2460507 to 2460559 |
| Kepler | kplr010019065 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-938 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 19.4) | — | 0.02081 +0.00074 −0.00077 | 89.65 +0.22 −0.17 | 0.409 +0.152 −0.240 | 66.42 +5.15 −5.74 | 5.606 +0.219 −0.111 | 433 +31 −32 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455672.80434 ± 0.00492, P 52.6299219 ± 0.000614 d, 421 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-938 b folded, Kepler](figures/Kepler-938_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-938 b subtracted; 34,029 points over 52.6541 d, white noise 25870 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.5945 d | 18580 | 0.892 | 6.052 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 25.189 d | 25410 | 0.852 | 6.005 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 13.71413 d | 17240 | 1.41 | 5.605 | 3 | candidate |
| 20.92723 d | 25940 | 0.69 | 5.538 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 0.5948806 d | 4537 | 0.495 | 5.212 | 81 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-938 b subtracted; 64,578 points over 1459.45 d, white noise 328 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.99017 d | 148.9 | 1 | 5.672 | 3 | candidate |
| 72.36337 d | 182.8 | 3.76 | 5.671 | 17 | candidate |
| 1.272906 d | 100.4 | 0.204 | 5.666 | 0 |  (0 transits with data) |
| 11.50951 d | 109 | 1.47 | 5.429 | 107 | candidate |
| 9.486636 d | 89.98 | 1.76 | 5.425 | 138 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

