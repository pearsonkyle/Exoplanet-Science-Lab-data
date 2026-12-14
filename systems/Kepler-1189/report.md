# Kepler-1189

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267991349 | 6 | 2 min | 103,330 | 2460313 to 2460584 |
| Kepler | kplr010684670 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-1189 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 285 | folded (SNR 16.1) | — | 0.01071 +0.00057 −0.00044 | 87.38 +1.75 −2.06 | 0.417 +0.218 −0.271 | 8.92 +1.03 −1.20 | 2.926 +0.221 −0.152 | 115 +13 −9 | ok, 282 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455695.03194 ± 0.00243, P 3.7886370 ± 0.0000218 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1189 b folded, Kepler](figures/Kepler-1189_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1189 b subtracted; 102,769 points over 271.472 d, white noise 14370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6329415 d | 1058 | 1.41 | 6.534 | 228 | candidate |
| 11.0116 d | 2290 | 4.52 | 5.955 | 13 | candidate |
| 3.921202 d | 2639 | 1.07 | 5.582 | 36 | unstable |
| 0.6690028 d | 1051 | 0.978 | 5.207 | 212 | candidate |
| 1.898749 d | 1517 | 1.27 | 5.169 | 77 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1189 b subtracted; 51,560 points over 1459.45 d, white noise 247.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.96557 d | 207 | 1.24 | 6.397 | 18 | candidate |
| 10.98849 d | 76.77 | 2.26 | 5.531 | 96 | alias |
| 56.80096 d | 153.3 | 2.22 | 4.934 | 20 | candidate |
| 27.85559 d | 92.44 | 2.88 | 4.785 | 38 | candidate |
| 5.260845 d | 66.72 | 0.885 | 4.468 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

