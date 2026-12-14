# Kepler-1062

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120043084 | 7 | 2 min | 122,691 | 2459391 to 2460533 |
| Kepler | kplr005940165 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1062 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 24.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455680.45273 ± 0.0016, P 9.3041497 ± 0.0000361 d, 511 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1062 b subtracted; 122,156 points over 1142.48 d, white noise 13790 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.99628 d | 8284 | 2.9 | 6.307 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 33.90736 d | 7152 | 1.16 | 5.977 | 5 | candidate |
| 8.648224 d | 2848 | 1.56 | 5.59 | 22 | unstable |
| 3.068752 d | 2753 | 0.576 | 5.256 | 55 | candidate |
| 8.541615 d | 2949 | 1.22 | 5.106 | 21 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1062 b subtracted; 49,997 points over 1426.41 d, white noise 362.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.03302 d | 301.8 | 3.19 | 7.269 | 15 | candidate (inconsistent depths: χ²/dof 4.6) |
| 85.97931 d | 278.2 | 3.97 | 7.11 | 13 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 7, 5.1σ; another planet's transit or a gap's edge?)) |
| 64.62078 d | 223 | 3.74 | 6.201 | 17 | candidate (one transit deviates (epoch 21, 3.6σ; another planet's transit or a gap's edge?)) |
| 20.55351 d | 176.8 | 1.94 | 5.931 | 50 | candidate |
| 6.139655 d | 82.27 | 2.56 | 5.876 | 172 | candidate (one transit deviates (epoch 104, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

