# Kepler-1074

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009573685 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1074 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 226 | folded (SNR 26.7) | — | 0.01769 +0.00052 −0.00056 | 89.31 +0.43 −0.36 | 0.246 +0.121 −0.152 | 20.53 +0.59 −0.66 | 2.175 +0.049 −0.044 | 313 +19 −19 | ok, 94 windows |

Kepler: too shallow to time transit by transit; all 244 transits folded at one period: T0 2455692.36409 ± 0.00179, P 5.9456658 ± 0.0000253 d, 323 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1074 b folded, Kepler](figures/Kepler-1074_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1074 b subtracted; 64,553 points over 1459.45 d, white noise 332.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.51757 d | 328.3 | 2.53 | 7.399 | 14 | threshold (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 11, 5.9σ; another planet's transit or a gap's edge?)) |
| 62.76106 d | 410.8 | 0.957 | 7.326 | 0 | threshold (0 transits with data) |
| 0.808854 d | 76.3 | 0.244 | 5.871 | 0 |  (0 transits with data) |
| 2.153641 d | 100.3 | 0.363 | 5.74 | 0 |  (0 transits with data) |
| 7.453191 d | 61.88 | 3.19 | 5.633 | 178 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

