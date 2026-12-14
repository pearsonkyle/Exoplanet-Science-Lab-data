# Kepler-1204

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159043952 | 2 | 2 min | 32,171 | 2460480 to 2460559 |
| Kepler | kplr006941084 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1204 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.33) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | folded (SNR 14.9) | — | 0.02152 +0.00099 −0.00091 | 89.68 +0.21 −0.20 | 0.461 +0.185 −0.277 | 81.34 +7.92 −11.48 | 7.355 +0.202 −0.184 | 463 +43 −38 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455689.86456 ± 0.00631, P 85.7360099 ± 0.00128 d, 421 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1204 b folded, Kepler](figures/Kepler-1204_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1204 b subtracted; 31,982 points over 79.3179 d, white noise 36060 ppm; periods 0.5 to 30.962 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6491503 d | 7419 | 0.442 | 5.272 | 69 | candidate |
| 8.399512 d | 11220 | 1.88 | 4.913 | 7 | candidate |
| 2.115903 d | 4712 | 2.82 | 4.671 | 21 | candidate |
| 1.266313 d | 3283 | 3.17 | 4.614 | 37 | candidate |
| 18.81873 d | 11360 | 2.46 | 4.613 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1204 b subtracted; 64,582 points over 1459.45 d, white noise 399.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.095795 d | 78.24 | 1.1 | 6.544 | 140 | candidate |
| 65.40513 d | 416.9 | 1.2 | 6.469 | 9 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 19, 7.2σ; another planet's transit or a gap's edge?)) |
| 5.611842 d | 88.52 | 1.79 | 5.857 | 238 | candidate |
| 16.59279 d | 116.5 | 3.15 | 5.827 | 79 | candidate |
| 19.8618 d | 121.4 | 3.34 | 5.781 | 67 | candidate (one transit deviates (epoch 27, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

