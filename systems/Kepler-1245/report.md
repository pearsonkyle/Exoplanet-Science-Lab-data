# Kepler-1245

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159449041 | 3 | 2 min | 50,315 | 2460480 to 2460559 |
| Kepler | kplr007604328 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1245 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 311 | folded (SNR 16.7) | — | 0.01511 +0.00062 −0.00061 | 88.29 +0.96 −0.74 | 0.390 +0.138 −0.212 | 13.12 +0.77 −0.87 | 2.374 +0.068 −0.078 | 228 +19 −18 | ok, 202 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 333 transits folded at one period: T0 2455692.98629 ± 0.00201, P 4.3540436 ± 0.0000207 d, 221 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1245 b folded, Kepler](figures/Kepler-1245_b_kepler_fold.svg)

## Kepler-1245 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |
| Kepler | 457 | folded (SNR 19.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 491 transits folded at one period: T0 2455694.30931 ± 0.00161, P 2.9365871 ± 0.0000112 d, 235 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1245 b, Kepler-1245 c subtracted; 50,034 points over 79.3181 d, white noise 33620 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.137288 d | 7851 | 0.359 | 5.561 | 65 | candidate |
| 2.151466 d | 11480 | 0.33 | 5.485 | 32 | candidate |
| 14.81142 d | 6976 | 5.19 | 5.39 | 5 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.495096 d | 5291 | 0.921 | 5.156 | 48 | candidate |
| 0.8764874 d | 5707 | 0.416 | 4.761 | 78 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1245 b, Kepler-1245 c subtracted; 64,595 points over 1459.45 d, white noise 441.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07672 d | 297.7 | 2.75 | 8.047 | 33 | threshold |
| 58.34097 d | 225.9 | 5.25 | 6.9 | 22 | candidate |
| 27.63478 d | 203.4 | 2.6 | 6.517 | 50 | candidate (inconsistent depths: χ²/dof 2.2) |
| 2.265581 d | 121.6 | 0.48 | 5.771 | 0 |  (0 transits with data) |
| 2.754619 d | 48.55 | 2.73 | 4.949 | 480 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

