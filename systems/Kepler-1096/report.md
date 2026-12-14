# Kepler-1096

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271255413 | 2 | 2 min | 35,558 | 2460507 to 2460559 |
| Kepler | kplr009411412 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1096 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 465 | folded (SNR 24.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 498 transits folded at one period: T0 2455694.71676 ± 0.00115, P 2.8922228 ± 0.00000789 d, 294 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1096 b subtracted; 35,396 points over 52.654 d, white noise 18210 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.882609 d | 15150 | 0.46 | 6.163 | 5 | candidate |
| 2.656265 d | 6968 | 0.455 | 5.506 | 19 | candidate |
| 0.9793403 d | 5187 | 0.29 | 5.289 | 50 | candidate |
| 0.5205636 d | 4634 | 0.186 | 5.244 | 96 | candidate |
| 1.981931 d | 2913 | 1.79 | 5.228 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1096 b subtracted; 64,578 points over 1459.45 d, white noise 358.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.65699 d | 254.9 | 2.54 | 6.663 | 23 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 12, 6.3σ; another planet's transit or a gap's edge?)) |
| 24.62326 d | 200.6 | 1.39 | 5.954 | 41 | candidate |
| 1.867307 d | 99.56 | 0.378 | 5.511 | 0 |  (0 transits with data) |
| 3.697988 d | 51.43 | 2.5 | 5.275 | 361 | candidate |
| 0.7773655 d | 61.77 | 0.359 | 5.135 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

