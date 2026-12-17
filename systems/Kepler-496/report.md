# Kepler-496

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137341066 | 2 | 2 min | 36,379 | 2460507 to 2460559 |
| Kepler | kplr005959753 | 18 | 29 min, 59 s | 228,956 | 2454965 to 2456424 |

## Kepler-496 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 61.1) | — | 0.02444 +0.00036 −0.00039 | 89.71 +0.19 −0.30 | 0.102 +0.102 −0.069 | 20.21 +0.34 −0.49 | 3.186 +0.064 −0.040 | 597 +17 −19 | ok, 151 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455693.96172 ± 0.00272, P 8.3086435 ± 0.0000537 d, 671 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-496 b folded, Kepler](figures/Kepler-496_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-496 b subtracted; 36,219 points over 52.6536 d, white noise 22550 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.574377 d | 9190 | 0.231 | 5.521 | 33 | candidate |
| 0.5247599 d | 3897 | 0.427 | 5.424 | 96 | candidate |
| 5.093372 d | 6776 | 1.15 | 5.242 | 11 | candidate |
| 1.049572 d | 5128 | 0.434 | 5.193 | 50 | alias |
| 8.285194 d | 9899 | 0.974 | 5.128 | 6 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-496 b subtracted; 228,393 points over 1459.45 d, white noise 305 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.06171 d | 271.2 | 2.24 | 6.802 | 15 | candidate |
| 94.00812 d | 311 | 2.58 | 6.312 | 9 | candidate |
| 2.368807 d | 91.77 | 0.436 | 5.861 | 51 | candidate |
| 1.336844 d | 57.6 | 0.603 | 5.771 | 90 | alias |
| 5.066516 d | 96.56 | 0.795 | 5.646 | 23 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

