# Kepler-1303

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164674711 | 7 | 2 min | 119,989 | 2459391 to 2460533 |
| Kepler | kplr006842682 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1303 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 137 | folded (SNR 13.5) | — | 0.01280 +0.00059 −0.00064 | 88.00 +0.47 −0.31 | 0.587 +0.070 −0.122 | 16.83 +0.81 −0.77 | 2.800 +0.228 −0.100 | 164 +15 −16 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455679.39941 ± 0.00241, P 7.5612317 ± 0.0000443 d, 149 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1303 b folded, Kepler](figures/Kepler-1303_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1303 b subtracted; 119,436 points over 1142.48 d, white noise 14910 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.48823 d | 7172 | 4.41 | 6.923 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 63.51768 d | 5415 | 4.86 | 6.729 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 57.11932 d | 3860 | 4.83 | 5.426 | 4 | candidate |
| 3.520753 d | 2927 | 0.689 | 5.187 | 45 | candidate |
| 6.268829 d | 3762 | 0.603 | 4.937 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1303 b subtracted; 49,998 points over 1426.41 d, white noise 271.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.249529 d | 80.73 | 0.511 | 5.757 | 0 |  (0 transits with data) |
| 99.66709 d | 274 | 2.1 | 5.575 | 8 | candidate |
| 5.273707 d | 128.5 | 0.36 | 4.956 | 0 |  (0 transits with data) |
| 0.8214152 d | 48.75 | 0.354 | 4.798 | 0 |  (0 transits with data) |
| 3.216789 d | 95.48 | 0.36 | 4.777 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

