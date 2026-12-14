# Kepler-1226

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27845000 | 6 | 2 min | 100,966 | 2460313 to 2460584 |
| Kepler | kplr012120484 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1226 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 15.2) | — | 0.01140 +0.00035 −0.00040 | 89.61 +0.27 −0.42 | 0.143 +0.142 −0.101 | 20.79 +0.55 −0.75 | 6.329 +0.148 −0.134 | 130 +8 −9 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455695.02897 ± 0.00569, P 17.2923212 ± 0.000234 d, 126 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1226 b folded, Kepler](figures/Kepler-1226_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1226 b subtracted; 100,417 points over 271.472 d, white noise 12230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.042846 d | 2017 | 0.817 | 6.2 | 68 | candidate |
| 61.63896 d | 9715 | 0.943 | 5.564 | 3 | alias (single event: one transit carries 56% of the SNR²) |
| 0.9426629 d | 1098 | 0.991 | 5.522 | 150 | candidate |
| 13.77363 d | 3665 | 1.3 | 5.517 | 10 | candidate |
| 1.256996 d | 996.5 | 1.59 | 5.452 | 110 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1226 b subtracted; 64,590 points over 1459.45 d, white noise 237.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.49069 d | 134.8 | 1.09 | 6.037 | 14 | candidate |
| 2.317367 d | 62.91 | 0.509 | 5.727 | 0 |  (0 transits with data) |
| 6.017907 d | 82.03 | 0.773 | 5.651 | 0 |  (0 transits with data) |
| 7.302987 d | 57.89 | 1.65 | 5.327 | 176 | candidate |
| 2.271462 d | 52.26 | 0.606 | 5.268 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

