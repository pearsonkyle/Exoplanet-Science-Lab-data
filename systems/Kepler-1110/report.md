# Kepler-1110

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351060274 | 1 | 2 min | 17,107 | 2460313 to 2460340 |
| Kepler | kplr003546060 | 14 | 29 min | 54,968 | 2455185 to 2456424 |

## Kepler-1110 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 27.8) | — | 0.02890 +0.00087 −0.00076 | 89.33 +0.43 −0.44 | 0.292 +0.162 −0.184 | 24.96 +1.11 −1.59 | 2.911 +0.083 −0.067 | 835 +51 −44 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455801.13834 ± 0.00221, P 9.6931653 ± 0.0000599 d, 921 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1110 b folded, Kepler](figures/Kepler-1110_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1110 b subtracted; 16,999 points over 26.6623 d, white noise 60430 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.158073 d | 32440 | 0.527 | 5.307 | 8 | candidate |
| 6.315291 d | 35280 | 0.87 | 5.267 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 1.052871 d | 17560 | 0.568 | 5.178 | 24 | candidate |
| 4.561831 d | 41250 | 0.585 | 5.048 | 4 | candidate |
| 2.200041 d | 29260 | 0.453 | 5.046 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1110 b subtracted; 54,805 points over 1238.54 d, white noise 675.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.688125 d | 326.6 | 0.759 | 5.938 | 0 |  (0 transits with data) |
| 22.00339 d | 406.6 | 1.32 | 5.796 | 36 | candidate |
| 10.33423 d | 222 | 2.05 | 5.638 | 107 | alias |
| 6.025309 d | 169.1 | 1.86 | 5.338 | 182 | candidate |
| 7.095533 d | 239.1 | 1.07 | 5.321 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

