# Kepler-766

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138036952 | 2 | 2 min | 36,886 | 2460313 to 2460367 |
| Kepler | kplr002721030 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-766 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 222 | folded (SNR 36) | — | 0.02462 +0.00051 −0.00047 | 88.73 +0.90 −1.14 | 0.218 +0.174 −0.153 | 9.82 +0.28 −0.57 | 4.742 +0.072 −0.055 | 606 +25 −23 | ok, 217 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 238 transits folded at one period: T0 2455694.51802 ± 0.00412, P 6.1002750 ± 0.0000597 d, 587 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-766 b folded, Kepler](figures/Kepler-766_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-766 b subtracted; 36,691 points over 54.5765 d, white noise 60450 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.37603 d | 29760 | 2.15 | 6.05 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 21.40019 d | 28080 | 3.31 | 5.905 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 6.35716 d | 27910 | 0.938 | 5.773 | 7 | unstable |
| 2.753402 d | 12710 | 1.42 | 5.295 | 19 | candidate |
| 4.265614 d | 17310 | 1.19 | 5.269 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-766 b subtracted; 64,622 points over 1459.45 d, white noise 660.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.832993 d | 290.9 | 0.164 | 6.073 | 0 |  (0 transits with data) |
| 15.06502 d | 213.8 | 2.3 | 5.796 | 87 | candidate |
| 0.9865549 d | 105.7 | 0.507 | 5.272 | 0 |  (0 transits with data) |
| 3.312873 d | 151.6 | 0.755 | 5.038 | 0 |  (0 transits with data) |
| 2.772252 d | 122.9 | 0.95 | 5.028 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

