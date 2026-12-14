# Kepler-1167

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273875149 | 2 | 2 min | 36,354 | 2460368 to 2460584 |
| Kepler | kplr010489345 | 11 | 29 min | 41,905 | 2455185 to 2456424 |

## Kepler-1167 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 862 | folded (SNR 23.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 923 transits folded at one period: T0 2455804.38781 ± 0.00123, P 1.0039399 ± 0.00000346 d, 396 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1167 b subtracted; 36,192 points over 216.641 d, white noise 56960 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.659325 d | 12490 | 0.872 | 5.501 | 29 | candidate |
| 2.02202 d | 14760 | 0.679 | 5.155 | 24 | alias |
| 0.8296498 d | 6917 | 1.18 | 5.085 | 59 | alias |
| 8.095038 d | 16510 | 1.75 | 4.971 | 7 | candidate |
| 0.7966351 d | 8648 | 0.688 | 4.9 | 62 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1167 b subtracted; 41,781 points over 1238.54 d, white noise 736.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.50712 d | 583.9 | 1.88 | 5.43 | 16 | candidate |
| 13.60254 d | 317.6 | 1.43 | 5.119 | 60 | candidate |
| 15.91808 d | 288.6 | 2.02 | 4.822 | 51 | candidate |
| 87.54843 d | 688.5 | 1.51 | 4.436 | 10 | candidate |
| 11.39779 d | 203.5 | 2.12 | 4.369 | 77 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

