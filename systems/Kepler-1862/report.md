# Kepler-1862

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27913951 | 4 | 2 min | 67,578 | 2460368 to 2460584 |
| Kepler | kplr011465950 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1862 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.11) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 13.6) | — | 0.02225 +0.00091 −0.00111 | 88.73 +0.25 −0.24 | 0.653 +0.068 −0.093 | 29.37 +2.29 −2.16 | 3.277 +0.135 −0.121 | 495 +41 −48 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455687.96872 ± 0.00279, P 16.0574706 ± 0.000106 d, 437 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1862 b folded, Kepler](figures/Kepler-1862_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1862 b subtracted; 67,253 points over 216.64 d, white noise 47810 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.90613 d | 20630 | 0.949 | 5.473 | 7 | residue |
| 3.51666 d | 13270 | 0.577 | 5.423 | 27 | candidate |
| 3.222467 d | 12280 | 0.661 | 5.37 | 27 | alias |
| 29.02276 d | 25270 | 1.77 | 5.365 | 3 | alias (single event: one transit carries 66% of the SNR²) |
| 7.331077 d | 12200 | 1.16 | 5.122 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1862 b subtracted; 64,567 points over 1459.45 d, white noise 668.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.61368 d | 362.2 | 1.09 | 6.046 | 17 | candidate |
| 12.39378 d | 328.1 | 0.811 | 5.753 | 0 |  (0 transits with data) |
| 8.289277 d | 165 | 1.81 | 5.454 | 163 | candidate |
| 9.047102 d | 231.1 | 0.932 | 5.176 | 0 |  (0 transits with data) |
| 8.736201 d | 198.9 | 1.23 | 5.163 | 79 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

