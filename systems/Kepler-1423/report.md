# Kepler-1423

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121599740 | 4 | 2 min | 68,125 | 2460313 to 2460533 |
| Kepler | kplr005865654 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1423 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 10.5) | — | 0.01432 +0.00065 −0.00067 | 89.11 +0.12 −0.10 | 0.676 +0.049 −0.065 | 43.41 +2.07 −2.07 | 3.175 +0.204 −0.128 | 205 +19 −19 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455698.32698 ± 0.00317, P 23.9555822 ± 0.00018 d, 152 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1423 b folded, Kepler](figures/Kepler-1423_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1423 b subtracted; 67,750 points over 220.275 d, white noise 13440 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.868414 d | 6027 | 0.7 | 6.259 | 14 | candidate |
| 24.30341 d | 6658 | 1.76 | 5.92 | 4 | residue |
| 0.9446627 d | 2653 | 0.441 | 5.869 | 98 | candidate |
| 17.48037 d | 9380 | 0.432 | 5.304 | 6 | candidate |
| 12.87905 d | 4701 | 1.44 | 5.199 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1423 b subtracted; 64,548 points over 1459.45 d, white noise 240.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.56187 d | 191.9 | 2.65 | 6.362 | 15 | candidate |
| 1.682027 d | 66.29 | 0.363 | 5.88 | 0 |  (0 transits with data) |
| 24.64585 d | 147.9 | 1.07 | 5.855 | 11 | alias |
| 2.430846 d | 92 | 0.272 | 5.783 | 0 |  (0 transits with data) |
| 14.01983 d | 146.4 | 0.623 | 5.773 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

