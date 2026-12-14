# Kepler-1175

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158986028 | 2 | 2 min | 30,629 | 2460480 to 2460559 |
| Kepler | kplr009945370 | 16 | 29 min | 63,167 | 2455003 to 2456424 |

## Kepler-1175 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 19.8) | — | 0.02986 +0.00106 −0.00102 | 89.30 +0.13 −0.13 | 0.669 +0.062 −0.087 | 54.32 +4.33 −4.29 | 4.181 +0.128 −0.106 | 892 +64 −60 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455726.69604 ± 0.00349, P 37.9456341 ± 0.000323 d, 791 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1175 b folded, Kepler](figures/Kepler-1175_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1175 b subtracted; 30,455 points over 79.3181 d, white noise 97250 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.396353 d | 24110 | 0.896 | 5.678 | 18 | candidate |
| 18.53306 d | 70940 | 0.619 | 5.371 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 14.52833 d | 56470 | 0.897 | 5.198 | 3 | alias (single event: one transit carries 56% of the SNR²) |
| 8.725475 d | 43920 | 0.654 | 5.154 | 6 | candidate |
| 14.82345 d | 54180 | 0.921 | 5.054 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1175 b subtracted; 62,931 points over 1421.2 d, white noise 577.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.786606 d | 453.5 | 0.237 | 6.159 | 0 |  (0 transits with data) |
| 34.63189 d | 352.2 | 1.49 | 5.776 | 38 | unstable |
| 30.79281 d | 311 | 2 | 5.649 | 36 | candidate |
| 16.40261 d | 251.4 | 1.37 | 5.624 | 61 | candidate |
| 21.90274 d | 251 | 1.51 | 5.151 | 58 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

