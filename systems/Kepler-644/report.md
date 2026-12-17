# Kepler-644

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271669616 | 4 | 2 min | 74,616 | 2460313 to 2460559 |
| Kepler | kplr007764367 | 16 | 29 min, 59 s | 99,214 | 2454965 to 2456424 |

## Kepler-644 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 58) | — | 0.01593 +0.00048 −0.00041 | 85.57 +1.66 −1.34 | 0.471 +0.110 −0.154 | 6.11 +0.40 −0.41 | 3.607 +0.065 −0.103 | 254 +16 −13 | ok, 388 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 419 transits folded at one period: T0 2455695.83786 ± 0.00297, P 3.1739164 ± 0.0000224 d, 272 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-644 b folded, Kepler](figures/Kepler-644_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-644 b subtracted; 74,216 points over 246.344 d, white noise 24160 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.83705 d | 17250 | 3.03 | 6.175 | 2 | untested (single event: one transit carries 59% of the SNR²) |
| 1.011941 d | 2074 | 3.93 | 5.75 | 105 | candidate |
| 16.19509 d | 8538 | 3.57 | 5.344 | 6 | alias (single event: one transit carries 61% of the SNR²) |
| 6.439705 d | 6598 | 1.59 | 5.302 | 16 | alias |
| 3.126962 d | 7789 | 0.433 | 5.139 | 33 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-644 b subtracted; 98,915 points over 1459.45 d, white noise 176.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9939564 d | 8.732 | 7.16 | 5.202 | 1273 | alias |
| 1.844241 d | 12.53 | 5.94 | 4.964 | 685 | alias |
| 60.30366 d | 108.4 | 2.4 | 4.869 | 20 | candidate |
| 8.279265 d | 20.32 | 8.44 | 4.609 | 156 | candidate |
| 3.206396 d | 20.85 | 3.21 | 4.552 | 383 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

