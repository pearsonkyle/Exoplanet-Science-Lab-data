# Kepler-1010

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158989909 | 3 | 2 min | 50,832 | 2460313 to 2460533 |
| Kepler | kplr008226050 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1010 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 29.2) | — | 0.02313 +0.00052 −0.00058 | 89.49 +0.18 −0.15 | 0.470 +0.097 −0.149 | 52.53 +3.58 −3.46 | 4.532 +0.058 −0.050 | 535 +24 −26 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455699.69238 ± 0.00397, P 34.2685270 ± 0.000323 d, 502 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1010 b folded, Kepler](figures/Kepler-1010_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1010 b subtracted; 50,527 points over 220.275 d, white noise 15230 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.41949 d | 10980 | 0.738 | 6.373 | 5 | candidate |
| 11.81474 d | 5503 | 1.81 | 6.156 | 7 | candidate |
| 14.45949 d | 6574 | 2.54 | 6.075 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 2.238617 d | 4161 | 0.684 | 5.943 | 33 | candidate |
| 29.96875 d | 6372 | 2.99 | 5.825 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1010 b subtracted; 64,586 points over 1459.45 d, white noise 281 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.38469 d | 129.3 | 3 | 8.812 | 76 | threshold |
| 36.76932 d | 142.8 | 3.07 | 7.044 | 38 | alias |
| 61.82962 d | 201 | 2.65 | 6.491 | 19 | candidate |
| 16.23162 d | 162.9 | 0.914 | 6.43 | 0 |  (0 transits with data) |
| 9.192355 d | 64.62 | 3.24 | 6.37 | 148 | alias (odd/even depths differ by 6.1σ; odd/even depths differ by 5.7σ (8 and 124 ppm): an eclipsing binary at 18.3847 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

