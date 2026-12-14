# Kepler-1122

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158664692 | 2 | 2 min | 30,306 | 2460480 to 2460559 |
| Kepler | kplr009641481 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1122 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 15.3) | — | 0.01735 +0.00062 −0.00059 | 89.80 +0.14 −0.21 | 0.176 +0.165 −0.125 | 50.82 +1.86 −2.63 | 6.281 +0.243 −0.147 | 301 +22 −20 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455705.56630 ± 0.00555, P 42.1911129 ± 0.000556 d, 292 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1122 b folded, Kepler](figures/Kepler-1122_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1122 b subtracted; 30,125 points over 79.318 d, white noise 27010 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.08073 d | 17190 | 0.953 | 6.565 | 4 | candidate |
| 21.65497 d | 18500 | 1.37 | 5.942 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 20.1345 d | 20770 | 1.02 | 5.758 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 7.714039 d | 11890 | 1.25 | 5.599 | 5 | candidate |
| 20.34792 d | 17270 | 1.34 | 5.406 | 2 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1122 b subtracted; 64,579 points over 1459.45 d, white noise 348.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.00167 d | 224 | 1.06 | 5.846 | 8 | candidate |
| 2.628938 d | 81.37 | 0.737 | 5.706 | 0 |  (0 transits with data) |
| 5.284108 d | 112 | 0.786 | 5.681 | 0 |  (0 transits with data) |
| 9.016913 d | 100.6 | 1.43 | 5.388 | 133 | candidate |
| 0.5547025 d | 53.75 | 0.276 | 5.035 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

