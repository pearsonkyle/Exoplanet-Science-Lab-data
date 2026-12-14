# Kepler-1183

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137550938 | 1 | 2 min | 17,309 | 2460313 to 2460340 |
| Kepler | kplr003749978 | 16 | 29 min | 63,172 | 2455003 to 2456424 |

## Kepler-1183 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 47 | folded (SNR 13.9) | — | 0.02245 +0.00090 −0.00085 | 89.64 +0.26 −0.36 | 0.229 +0.199 −0.158 | 35.79 +1.90 −2.33 | 6.036 +0.199 −0.311 | 504 +41 −37 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455707.06590 ± 0.00457, P 28.5067913 ± 0.000317 d, 518 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1183 b folded, Kepler](figures/Kepler-1183_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1183 b subtracted; 17,198 points over 26.6623 d, white noise 65520 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.966921 d | 23460 | 2.37 | 5.937 | 5 | candidate (single event: one transit carries 67% of the SNR²) |
| 11.3942 d | 37600 | 1.46 | 5.862 | 3 | alias (single event: one transit carries 72% of the SNR²) |
| 10.58778 d | 37050 | 1.43 | 5.713 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 6.204425 d | 54990 | 0.461 | 5.691 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 12.77262 d | 47850 | 1.14 | 5.52 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1183 b subtracted; 62,959 points over 1421.19 d, white noise 774 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.44111 d | 443.7 | 1.44 | 5.721 | 35 | candidate |
| 15.03604 d | 279.6 | 1.43 | 5.423 | 73 | candidate |
| 1.151075 d | 106 | 0.745 | 5.4 | 0 |  (0 transits with data) |
| 1.13869 d | 143.7 | 0.39 | 5.349 | 0 |  (0 transits with data) |
| 15.73196 d | 256.3 | 1.63 | 5.325 | 82 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

