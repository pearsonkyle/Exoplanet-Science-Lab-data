# Kepler-1558

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158322085 | 11 | 30 min, 10 min, 2 min | 84,710 | 2458683 to 2460559 |
| Kepler | kplr010000941 | 18 | 29 min, 59 s | 163,735 | 2454965 to 2456424 |

## Kepler-1558 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 358 | folded (SNR 11.7) | — | 0.00790 +0.00078 −0.00082 | 88.80 +0.80 −1.05 | 0.251 +0.218 −0.171 | 11.99 +0.45 −0.38 | 2.160 +0.102 −0.179 | 62 +13 −12 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 383 transits folded at one period: T0 2455695.70865 ± 0.00132, P 3.5047077 ± 0.000011 d, 70.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1558 b folded, Kepler](figures/Kepler-1558_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1558 b subtracted; 84,216 points over 1875.84 d, white noise 4385 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82287 d | 81680 | 0.64 | 20.38 | 0 | threshold (0 transits with data) |
| 99.48924 d | 79120 | 0.448 | 20.27 | 0 |  (0 transits with data) |
| 82.5639 d | 31980 | 0.262 | 13.87 | 1 |  (1 transit with data) |
| 69.17894 d | 35020 | 0.262 | 13.56 | 0 |  (0 transits with data) |
| 58.41551 d | 20860 | 0.262 | 11.71 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1558 b subtracted; 162,997 points over 1459.45 d, white noise 146.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.60554 d | 523.7 | 5.02 | 24.83 | 16 | threshold (inconsistent depths: χ²/dof 25.1; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (646 and 427 ppm): an eclipsing binary at 161.2111 d?; secondary eclipse at phase 0.744, 90% of the transit's depth (SNR 21.3): a companion that bright is a star (eclipsing binary)) |
| 0.9375825 d | 45.02 | 8.82 | 23.8 | 1343 | threshold (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (40 and 53 ppm): an eclipsing binary at 1.8752 d?; odd/even transits offset by -86.0 min (7.0σ): an eccentric eclipsing binary at 1.8752 d?) |
| 0.7397089 d | 43.4 | 6.92 | 23.4 | 1699 | threshold (inconsistent depths: χ²/dof 6.0) |
| 0.8222979 d | 41.44 | 8.16 | 22.5 | 1525 | threshold (inconsistent depths: χ²/dof 5.7) |
| 0.666037 d | 40.06 | 6.44 | 22.23 | 1879 | threshold (inconsistent depths: χ²/dof 6.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

