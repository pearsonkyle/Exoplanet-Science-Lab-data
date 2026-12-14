# Kepler-1235

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164830167 | 10 | 30 min, 10 min, 2 min | 99,165 | 2458683 to 2460559 |
| Kepler | kplr008081899 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1235 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 1.59) | — | — | — | — | — | — | — | not run |
| Kepler | 327 | folded (SNR 13.7) | — | 0.00785 +0.00032 −0.00033 | 88.59 +0.98 −1.08 | 0.290 +0.191 −0.201 | 11.69 +0.69 −0.87 | 2.597 +0.125 −0.104 | 62 +5 −5 | ok, 307 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 347 transits folded at one period: T0 2455693.37333 ± 0.00225, P 4.1605957 ± 0.0000222 d, 60.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1235 b folded, Kepler](figures/Kepler-1235_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1235 b subtracted; 98,640 points over 1875.84 d, white noise 5670 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.7365 d | 4972 | 2.58 | 7.953 | 4 | candidate |
| 95.20102 d | 7025 | 3.31 | 7.702 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 76.37287 d | 4968 | 2 | 7.109 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 91.92529 d | 4230 | 2.81 | 6.984 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 86.48839 d | 5270 | 2.37 | 6.842 | 2 | alias (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1235 b subtracted; 64,575 points over 1459.45 d, white noise 161.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.68612 d | 145 | 1.28 | 6.165 | 13 | candidate |
| 2.166248 d | 28.98 | 1.01 | 5.688 | 32 | candidate |
| 1.083121 d | 21.27 | 0.796 | 5.237 | 0 |  (0 transits with data) |
| 1.65325 d | 29.71 | 0.61 | 5.17 | 0 |  (0 transits with data) |
| 0.8081482 d | 23.62 | 0.393 | 4.73 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

