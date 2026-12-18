# L 168-9

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234994474 | 7 | 2 min | 107,496 | 2458325 to 2461233 |

## L 168-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 110 | folded (SNR 38.3) | — | 0.02417 +0.00039 −0.00042 | 85.48 +0.74 −0.67 | 0.582 +0.053 −0.068 | 7.37 +0.40 −0.36 | 1.232 +0.012 −0.013 | 584 +19 −20 | ok, 109 windows |

TESS: too shallow to time transit by transit; all 130 transits folded at one period: T0 2459779.41523 ± 0.00109, P 1.4015257 ± 0.00000182 d, 569 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (89 velocities: HARPS post-2015, 42; ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 13; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 34; left out as too coarse for this planet: HARPS pre-2015): K 3.23 +0.57 −0.61 m/s, mass 0.0128 +0.0023 −0.0024 M Jup (4.1 M⊕), e 0.094 +0.083 −0.066 (consistent with zero: under 0.234 at 95%). The catalogue: K 3.2 m/s, 0.01280565 M Jup, e 0.

![L 168-9 b folded, TESS](figures/L_168-9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** L 168-9 b subtracted; 106,918 points over 2907.49 d, white noise 728.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.47554 d | 695.5 | 3.04 | 10.71 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 65.99652 d | 695.5 | 3.04 | 10.71 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 87.99536 d | 695.5 | 3.04 | 10.71 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 70.39629 d | 695.5 | 3.04 | 10.71 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 52.79737 d | 526.9 | 3.06 | 10.03 | 3 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 0, -3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

