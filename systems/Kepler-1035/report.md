# Kepler-1035

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158927791 | 8 | 30 min, 10 min, 2 min | 80,945 | 2458683 to 2460559 |
| Kepler | kplr007273277 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1035 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 77 | not recovered (fold SNR 4.27) | — | — | — | — | — | — | — | not run |
| Kepler | 491 | folded (SNR 35.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 534 transits folded at one period: T0 2455688.65646 ± 0.00121, P 2.7140721 ± 0.00000774 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1035 b subtracted; 80,493 points over 1875.84 d, white noise 3357 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.05089 d | 605700 | 0.304 | 174.7 | 0 | residue (0 transits with data) |
| 76.3276 d | 268900 | 0.304 | 116 | 0 | residue (0 transits with data) |
| 66.61677 d | 237300 | 0.304 | 109 | 0 | residue (0 transits with data) |
| 65.88911 d | 152800 | 0.304 | 89.25 | 1 | residue (1 transit with data) |
| 80.53118 d | 152500 | 0.304 | 89.23 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1035 b subtracted; 65,037 points over 1470.42 d, white noise 107.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.10837 d | 75.47 | 3.04 | 6.521 | 18 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 17, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.0σ (113 and 43 ppm): an eclipsing binary at 134.2167 d?) |
| 0.7878329 d | 16.86 | 0.45 | 5.507 | 0 |  (0 transits with data) |
| 5.219416 d | 20.96 | 1.89 | 5.494 | 261 | candidate |
| 0.577156 d | 18.37 | 0.263 | 5.343 | 0 |  (0 transits with data) |
| 1.491196 d | 15.48 | 0.87 | 5.087 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

