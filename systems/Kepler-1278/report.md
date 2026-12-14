# Kepler-1278

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164413187 | 8 | 30 min, 10 min, 2 min | 63,242 | 2458683 to 2460533 |
| Kepler | kplr007259298 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1278 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 410 | folded (SNR 15.7) | — | 0.00865 +0.00034 −0.00034 | 83.86 +0.70 −0.68 | 0.718 +0.045 −0.057 | 6.71 +0.33 −0.34 | 2.640 +0.150 −0.131 | 75 +6 −6 | ok, 388 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 445 transits folded at one period: T0 2455695.85282 ± 0.00219, P 3.2394139 ± 0.0000168 d, 67 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1278 b folded, Kepler](figures/Kepler-1278_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1278 b subtracted; 62,839 points over 1849.77 d, white noise 5217 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.20344 d | 4734 | 3.03 | 7.357 | 4 | candidate |
| 80.78901 d | 4174 | 3.88 | 7.282 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.73232 d | 6541 | 2.55 | 7.191 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 98.93871 d | 4795 | 2.55 | 7.076 | 4 | alias (single event: one transit carries 54% of the SNR²) |
| 69.03275 d | 5176 | 5 | 6.978 | 2 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1278 b subtracted; 64,578 points over 1459.45 d, white noise 169.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.27166 d | 34.37 | 0.971 | 6.019 | 0 |  (0 transits with data) |
| 4.543178 d | 34.1 | 1.69 | 5.533 | 286 | alias |
| 2.705365 d | 32.3 | 0.936 | 5.058 | 0 |  (0 transits with data) |
| 4.573298 d | 21 | 3.67 | 5.03 | 295 | candidate |
| 0.7502432 d | 25.79 | 0.388 | 4.972 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

