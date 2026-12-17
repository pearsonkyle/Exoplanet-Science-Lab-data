# Kepler-914

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159386728 | 9 | 30 min, 10 min, 2 min | 77,837 | 2458683 to 2460533 |
| Kepler | kplr008685497 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-914 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 309 | folded (SNR 25) | — | 0.01111 +0.00060 −0.00053 | 85.15 +0.43 −0.40 | 0.762 +0.045 −0.047 | 9.04 +0.37 −0.34 | 2.484 +0.162 −0.186 | 124 +14 −11 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 330 transits folded at one period: T0 2455688.63550 ± 0.00191, P 4.4096798 ± 0.0000199 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-914 b folded, Kepler](figures/Kepler-914_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-914 b subtracted; 77,344 points over 1849.77 d, white noise 5534 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.08866 d | 3538 | 3.86 | 7.66 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 76.51418 d | 4130 | 3.55 | 7.647 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 96.00773 d | 4184 | 3.01 | 7.576 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 80.12799 d | 4344 | 3.88 | 7.575 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 31.54433 d | 2837 | 3.27 | 7.407 | 7 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-914 b subtracted; 65,036 points over 1470.42 d, white noise 149.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.78579 d | 56.54 | 1.58 | 5.959 | 100 | candidate |
| 0.8565988 d | 27.99 | 0.381 | 5.728 | 0 |  (0 transits with data) |
| 1.339448 d | 32.18 | 0.439 | 5.703 | 0 |  (0 transits with data) |
| 1.854219 d | 30.26 | 0.696 | 5.7 | 0 |  (0 transits with data) |
| 3.715399 d | 36.46 | 0.852 | 5.31 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

