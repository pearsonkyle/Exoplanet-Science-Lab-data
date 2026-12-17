# Kepler-930

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274031725 | 9 | 30 min, 10 min, 2 min | 88,047 | 2458683 to 2460559 |
| Kepler | kplr006803855 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-930 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 11.8) | — | 0.01426 +0.00063 −0.00063 | 89.23 +0.09 −0.09 | 0.765 +0.040 −0.043 | 56.89 +3.71 −3.44 | 6.372 +0.237 −0.213 | 203 +18 −18 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455696.32932 ± 0.00561, P 71.4521266 ± 0.000951 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-930 b folded, Kepler](figures/Kepler-930_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-930 b subtracted; 87,685 points over 1875.84 d, white noise 7429 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.80179 d | 7271 | 1.47 | 6.65 | 5 | candidate |
| 74.91627 d | 5743 | 3.79 | 6.603 | 3 | unstable |
| 65.30907 d | 10230 | 2.29 | 5.842 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 36.43688 d | 3235 | 3.78 | 5.702 | 7 | candidate (single event: one transit carries 53% of the SNR²) |
| 96.95294 d | 10160 | 2.1 | 5.667 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-930 b subtracted; 64,562 points over 1459.45 d, white noise 187.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.78528 d | 56.4 | 2.45 | 5.5 | 82 | candidate |
| 7.365415 d | 41.84 | 1.96 | 5.399 | 182 | candidate |
| 29.11676 d | 80.89 | 1.97 | 5.384 | 47 | candidate |
| 11.27344 d | 48.23 | 2.08 | 5.194 | 120 | candidate |
| 4.949606 d | 33.57 | 1.88 | 5.181 | 269 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

