# Kepler-1056

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268935452 | 5 | 2 min | 89,001 | 2460313 to 2460559 |
| Kepler | kplr009973109 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-1056 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 21.4) | — | 0.02072 +0.00162 −0.00104 | 89.00 +0.54 −0.70 | 0.615 +0.186 −0.280 | 35.12 +6.62 −8.27 | 4.873 +0.174 −0.120 | 429 +70 −42 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455681.17265 ± 0.00414, P 27.4957142 ± 0.00027 d, 386 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1056 b folded, Kepler](figures/Kepler-1056_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1056 b subtracted; 88,579 points over 246.344 d, white noise 17330 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.268184 d | 5652 | 0.281 | 6.196 | 54 | candidate (odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (8593 and 2965 ppm): an eclipsing binary at 4.5364 d?) |
| 14.25598 d | 6305 | 1.27 | 5.704 | 8 | candidate |
| 1.373732 d | 1957 | 1.16 | 5.633 | 91 | candidate |
| 15.31592 d | 4756 | 1.74 | 5.596 | 10 | candidate |
| 15.76644 d | 5755 | 1.43 | 5.456 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1056 b subtracted; 51,554 points over 1459.45 d, white noise 330.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.09863 d | 106.8 | 5.3 | 7.597 | 65 | candidate |
| 7.076694 d | 81.55 | 2.69 | 6.365 | 152 | candidate |
| 14.15334 d | 109.2 | 2.76 | 5.981 | 73 | alias |
| 21.22991 d | 133.5 | 2.29 | 5.463 | 50 | candidate |
| 9.002814 d | 129.6 | 1.01 | 5.432 | 9 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

