# Kepler-1324

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137090755 | 2 | 2 min | 36,283 | 2460507 to 2460559 |
| Kepler | kplr005184911 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1324 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 316 | folded (SNR 25.9) | — | 0.02041 +0.00059 −0.00061 | 86.97 +0.22 −0.20 | 0.770 +0.029 −0.035 | 14.61 +0.51 −0.51 | 1.445 +0.064 −0.059 | 417 +24 −24 | ok, 316 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 349 transits folded at one period: T0 2455695.62397 ± 0.00117, P 4.1158269 ± 0.0000115 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1324 b folded, Kepler](figures/Kepler-1324_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1324 b subtracted; 36,115 points over 52.6508 d, white noise 24920 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.577561 d | 5987 | 2.55 | 5.468 | 10 | candidate |
| 0.8374444 d | 8135 | 0.201 | 5.402 | 61 | candidate |
| 0.896299 d | 5662 | 0.412 | 5.156 | 56 | candidate |
| 2.536666 d | 7950 | 0.596 | 4.991 | 19 | candidate |
| 0.750941 d | 5047 | 0.39 | 4.849 | 66 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1324 b subtracted; 64,522 points over 1459.45 d, white noise 335.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.32999 d | 95.39 | 4.82 | 8.174 | 111 | threshold (inconsistent depths: χ²/dof 2.6) |
| 93.09252 d | 251.1 | 5.59 | 7.876 | 13 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 11.2) |
| 3.093155 d | 104.2 | 0.571 | 6.054 | 0 |  (0 transits with data) |
| 1.450305 d | 40.7 | 1.35 | 5.331 | 676 | alias (inconsistent depths: χ²/dof 1.2) |
| 2.748346 d | 40.36 | 2.19 | 4.925 | 488 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

