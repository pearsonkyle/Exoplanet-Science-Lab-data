# Kepler-1239

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275496016 | 4 | 2 min | 73,084 | 2460313 to 2460559 |
| Kepler | kplr006867555 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1239 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 21) | — | 0.01560 +0.00047 −0.00042 | 87.94 +1.33 −1.49 | 0.323 +0.190 −0.205 | 8.97 +0.49 −0.74 | 4.242 +0.132 −0.129 | 243 +15 −13 | ok, 224 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 237 transits folded at one period: T0 2455803.97213 ± 0.0037, P 5.1910402 ± 0.0000538 d, 234 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1239 b folded, Kepler](figures/Kepler-1239_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1239 b subtracted; 72,727 points over 246.344 d, white noise 42710 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.00556 d | 11710 | 12.2 | 6.571 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 1.278824 d | 3163 | 4.04 | 6.181 | 81 | candidate |
| 14.49529 d | 15500 | 1.83 | 5.326 | 6 | candidate (one transit deviates (epoch 15, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (6286 and 24444 ppm): an eclipsing binary at 28.9906 d?) |
| 4.315882 d | 8203 | 1.51 | 5.154 | 24 | candidate |
| 4.614928 d | 5998 | 2.72 | 5.083 | 23 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1239 b subtracted; 54,777 points over 1238.54 d, white noise 435.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.501992 d | 105 | 3.93 | 7.568 | 155 | threshold |
| 15.00295 d | 116.4 | 4.56 | 6.387 | 77 | alias |
| 2.500611 d | 46.55 | 4.09 | 5.856 | 456 | alias |
| 30.00622 d | 130 | 5.74 | 5.581 | 37 | alias |
| 2.55951 d | 91.16 | 0.99 | 5.568 | 7 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

