# Kepler-1572

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123413463 | 11 | 30 min, 10 min, 2 min | 101,070 | 2458683 to 2460559 |
| Kepler | kplr009872831 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1572 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 12.7) | — | 0.00976 +0.00046 −0.00049 | 84.47 +0.28 −0.30 | 0.867 +0.014 −0.016 | 9.00 +0.36 −0.34 | 2.416 +0.081 −0.065 | 95 +9 −9 | ok, 233 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455714.02567 ± 0.00212, P 5.4954537 ± 0.0000284 d, 73.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1572 b folded, Kepler](figures/Kepler-1572_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1572 b subtracted; 100,506 points over 1875.84 d, white noise 6151 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.56076 d | 7512 | 1.62 | 7.339 | 2 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 13, 6.1σ; another planet's transit or a gap's edge?)) |
| 95.17988 d | 5281 | 2.92 | 6.602 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 61.65035 d | 4182 | 1.62 | 6.567 | 5 | alias (one transit deviates (epoch 29, -3.2σ; another planet's transit or a gap's edge?)) |
| 96.35289 d | 10520 | 1.27 | 6.462 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 86.78277 d | 4789 | 1.91 | 6.27 | 3 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1572 b subtracted; 62,943 points over 1421.2 d, white noise 178.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.509698 d | 34.87 | 0.21 | 5.727 | 0 |  (0 transits with data) |
| 16.09582 d | 77.77 | 1.2 | 5.638 | 37 | candidate |
| 3.490448 d | 38.42 | 1.05 | 5.367 | 46 | candidate |
| 2.755181 d | 46.32 | 0.563 | 5.362 | 0 |  (0 transits with data) |
| 1.931764 d | 31.33 | 0.855 | 5.335 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

