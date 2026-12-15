# Kepler-1601

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120571308 | 7 | 30 min, 10 min, 2 min | 50,071 | 2458683 to 2460533 |
| Kepler | kplr002831055 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1601 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | part by part | — | 0.18066 +0.00955 −0.00806 | 89.05 +0.65 −0.87 | 0.106 +0.096 −0.074 | 6.43 +0.24 −0.23 | 3.178 +0.119 −0.137 | 32640 +3542 −2846 | ok, not converged, 79 windows |
| Kepler | 603 | folded (SNR 12) | — | 0.00686 +0.00028 −0.00028 | 88.66 +0.96 −1.22 | 0.159 +0.140 −0.113 | 6.74 +0.22 −0.22 | 2.482 +0.078 −0.083 | 47 +4 −4 | ok, 578 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459404.46734 ± null, P 2.2619377 ± 0.00145 d, 3610 ppm in the fold.

Kepler: too shallow to time transit by transit; all 651 transits folded at one period: T0 2455693.94373 ± 0.00192, P 2.2092153 ± 0.0000101 d, 48.8 ppm in the fold.

TESS fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1601 b folded, TESS](figures/Kepler-1601_b_tess_fold.svg)

![Kepler-1601 b folded, Kepler](figures/Kepler-1601_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1601 b subtracted; 49,772 points over 1849.75 d, white noise 7293 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 1.99. Listed: 1.132191 d (18560 ppm, SNR 11.11, 154 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7537191 d | 17500 | 3.8 | 12.95 | 235 | residue (secondary eclipse at phase 0.455, 65% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 1.132191 d | 18560 | 3.96 | 11.11 | 154 | threshold (secondary eclipse at phase 0.316, 80% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 1.507436 d | 17280 | 3.77 | 9.142 | 120 | residue (secondary eclipse at phase 0.504, 103% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 2.261168 d | 18950 | 3.88 | 8.307 | 79 | residue (secondary eclipse at phase 0.322, 93% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 1.885008 d | 16280 | 4.05 | 7.871 | 94 | threshold (secondary eclipse at phase 0.403, 95% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1601 b subtracted; 64,585 points over 1459.45 d, white noise 186.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.50114 d | 87.05 | 3.95 | 5.802 | 25 | candidate |
| 4.914261 d | 41.91 | 1.28 | 5.28 | 166 | candidate |
| 1.921606 d | 31.97 | 0.735 | 4.86 | 0 |  (0 transits with data) |
| 1.131161 d | 29.59 | 0.503 | 4.857 | 0 |  (0 transits with data) |
| 1.816603 d | 33.9 | 0.587 | 4.746 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

