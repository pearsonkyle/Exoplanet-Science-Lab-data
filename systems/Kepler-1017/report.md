# Kepler-1017

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237188153 | 7 | 2 min | 123,952 | 2459391 to 2460533 |
| Kepler | kplr004989057 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1017 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.1) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | folded (SNR 33.3) | — | 0.02002 +0.00081 −0.00077 | 87.80 +0.23 −0.21 | 0.683 +0.040 −0.055 | 17.73 +0.68 −0.65 | 2.359 +0.116 −0.077 | 401 +33 −30 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455679.60751 ± 0.00196, P 7.2339888 ± 0.0000345 d, 379 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1017 b folded, Kepler](figures/Kepler-1017_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1017 b subtracted; 123,426 points over 1142.48 d, white noise 9278 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.6881 d | 2451 | 1.69 | 6.038 | 14 | candidate |
| 4.568691 d | 2082 | 0.792 | 5.947 | 41 | candidate |
| 20.15713 d | 3050 | 1.22 | 5.33 | 10 | candidate |
| 0.8223731 d | 796.2 | 0.798 | 5.146 | 209 | alias |
| 5.210326 d | 1371 | 1.65 | 4.953 | 31 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1017 b subtracted; 50,000 points over 1426.41 d, white noise 241.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.15859 d | 231.8 | 2.61 | 7.236 | 14 | candidate (one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?)) |
| 39.06738 d | 189.8 | 1.79 | 6.553 | 26 | candidate (one transit deviates (epoch 3, 3.6σ; another planet's transit or a gap's edge?)) |
| 46.0965 d | 119.7 | 3.43 | 5.454 | 23 | alias (one transit deviates (epoch 1, 4.3σ; another planet's transit or a gap's edge?)) |
| 52.40031 d | 132.5 | 3.29 | 5.179 | 17 | candidate (one transit deviates (epoch 2, 4.5σ; another planet's transit or a gap's edge?)) |
| 8.670414 d | 71.62 | 1.68 | 4.971 | 112 | alias (one transit deviates (epoch 22, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

