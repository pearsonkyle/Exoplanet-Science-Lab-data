# Kepler-1327

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299153388 | 11 | 30 min, 10 min, 3 min, 2 min | 108,820 | 2458683 to 2460559 |
| Kepler | kplr012008872 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1327 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.02) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 23.5) | — | 0.01376 +0.00042 −0.00036 | 89.34 +0.46 −0.63 | 0.268 +0.209 −0.182 | 22.88 +0.96 −1.88 | 4.848 +0.130 −0.140 | 189 +12 −10 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455689.56537 ± 0.00417, P 14.8878751 ± 0.000148 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 25040 m/s, mass < 380 M Jup (95%), e held.

![Kepler-1327 b folded, Kepler](figures/Kepler-1327_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1327 b subtracted; 108,232 points over 1875.84 d, white noise 8564 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82014 d | 167500 | 1.02 | 19.88 | 0 |  (0 transits with data) |
| 70.13591 d | 74300 | 0.354 | 14.56 | 1 |  (1 transit with data) |
| 96.57173 d | 49740 | 0.522 | 12.28 | 1 |  (1 transit with data; odd/even depths differ by 6.1σ (50127 and 10027 ppm): an eclipsing binary at 193.1435 d?) |
| 92.8401 d | 7693 | 4.11 | 8.314 | 3 | candidate |
| 35.06789 d | 8020 | 0.566 | 6.573 | 6 | alias (odd/even depths differ by 9.7σ (3336 and 37101 ppm): an eclipsing binary at 70.1358 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1327 b subtracted; 64,577 points over 1459.45 d, white noise 205.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.66419 d | 67.39 | 1.6 | 5.573 | 116 | candidate |
| 7.256384 d | 68.24 | 0.899 | 5.268 | 0 |  (0 transits with data) |
| 9.691909 d | 64.53 | 1.32 | 5.258 | 90 | candidate |
| 2.118283 d | 39.14 | 0.706 | 5.044 | 0 |  (0 transits with data) |
| 9.032776 d | 57.73 | 1.4 | 5.025 | 125 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
