# Kepler-243

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164886497 | 6 | 2 min | 104,182 | 2459391 to 2460533 |
| Kepler | kplr006587280 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-243 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.69) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 56.3) | — | 0.02664 +0.00061 −0.00062 | 88.50 +0.40 −0.31 | 0.419 +0.073 −0.100 | 16.04 +0.60 −0.57 | 2.551 +0.054 −0.048 | 710 +33 −33 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455676.58506 ± 0.00221, P 5.7154237 ± 0.0000307 d, 755 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-243 b folded, Kepler](figures/Kepler-243_b_kepler_fold.svg)

## Kepler-243 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 10.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455680.82847 ± 0.00131, P 20.0261136 ± 0.0000637 d, 357 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-243 b, Kepler-243 c subtracted; 103,765 points over 1142.48 d, white noise 30790 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.78878 d | 38340 | 5.01 | 14.21 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 75.83103 d | 37500 | 5.01 | 14.11 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 84.25879 d | 30340 | 5.45 | 13.42 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?)) |
| 42.12931 d | 31160 | 5.01 | 13.27 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?)) |
| 78.88754 d | 32550 | 5.01 | 12.61 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-243 b, Kepler-243 c subtracted; 50,004 points over 1426.41 d, white noise 343.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.99659 d | 128 | 3.49 | 5.848 | 46 | candidate |
| 54.68644 d | 265.1 | 1.7 | 5.718 | 22 | candidate (one transit deviates (epoch 18, 5.2σ; another planet's transit or a gap's edge?)) |
| 4.640612 d | 113.6 | 0.659 | 5.042 | 0 |  (0 transits with data) |
| 39.85822 d | 199.7 | 2.06 | 4.826 | 23 | alias (single event: one transit carries 51% of the SNR²) |
| 50.02448 d | 151.9 | 3.89 | 4.7 | 19 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

