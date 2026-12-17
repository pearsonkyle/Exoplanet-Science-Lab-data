# Kepler-618

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405719849 | 2 | 2 min | 29,492 | 2460480 to 2460559 |
| Kepler | kplr010718726 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-618 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 303 | folded (SNR 40.8) | — | 0.01748 +0.00030 −0.00032 | 88.68 +0.91 −0.99 | 0.202 +0.139 −0.138 | 8.75 +0.22 −0.32 | 3.119 +0.049 −0.035 | 306 +10 −11 | ok, 299 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 318 transits folded at one period: T0 2455693.75700 ± 0.00274, P 3.5957702 ± 0.0000234 d, 312 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-618 b folded, Kepler](figures/Kepler-618_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-618 b subtracted; 29,326 points over 79.3179 d, white noise 17160 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.97302 d | 10080 | 3.57 | 6.61 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 7.983492 d | 7701 | 1.52 | 6.502 | 6 | candidate |
| 14.18281 d | 5974 | 3.34 | 6.202 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 15.00873 d | 7452 | 2.93 | 6.101 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 26.23266 d | 11740 | 1.43 | 5.67 | 2 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-618 b subtracted; 51,319 points over 1459.45 d, white noise 296.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.825093 d | 68.61 | 0.728 | 6.059 | 0 |  (0 transits with data) |
| 3.498585 d | 77.17 | 1.03 | 5.704 | 25 | residue |
| 8.282837 d | 97.92 | 1.42 | 5.638 | 106 | candidate |
| 1.806077 d | 67.65 | 0.542 | 5.199 | 0 |  (0 transits with data) |
| 2.627661 d | 64.02 | 0.888 | 5.156 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

