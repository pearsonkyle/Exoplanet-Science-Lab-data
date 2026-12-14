# Kepler-1206

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27649203 | 4 | 2 min | 68,009 | 2460368 to 2460584 |
| Kepler | kplr011670125 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-1206 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 1063 | folded (SNR 24.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1149 transits folded at one period: T0 2455713.48611 ± 0.00105, P 1.2169977 ± 0.00000311 d, 369 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1206 b subtracted; 67,669 points over 216.64 d, white noise 56830 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.941115 d | 20330 | 0.412 | 5.5 | 24 | alias (odd/even depths differ by 3.2σ) |
| 23.13447 d | 42510 | 0.975 | 5.372 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 8.774677 d | 25090 | 0.533 | 5.148 | 11 | alias |
| 0.9471079 d | 11260 | 0.283 | 5.022 | 97 | alias |
| 1.658115 d | 11500 | 0.472 | 4.967 | 55 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1206 b subtracted; 62,973 points over 1421.2 d, white noise 686 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.302973 d | 46.05 | 7.32 | 7.272 | 1010 | residue |
| 0.5890014 d | 31.51 | 4.62 | 5.882 | 2224 | alias (inconsistent depths: χ²/dof 1.1) |
| 0.9393779 d | 140.3 | 0.354 | 5.749 | 0 |  (0 transits with data) |
| 2.606503 d | 65.5 | 3.66 | 5.196 | 506 | candidate |
| 1.178157 d | 40.88 | 3.95 | 4.997 | 1111 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

