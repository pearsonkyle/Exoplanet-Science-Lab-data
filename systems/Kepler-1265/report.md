# Kepler-1265

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164781761 | 3 | 2 min | 46,091 | 2460480 to 2460559 |
| Kepler | kplr010059645 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1265 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 208 | folded (SNR 15.2) | — | 0.01709 +0.00118 −0.00115 | 88.57 +0.74 −0.50 | 0.484 +0.142 −0.245 | 19.12 +1.19 −1.08 | 2.266 +0.279 −0.149 | 292 +42 −38 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 223 transits folded at one period: T0 2455692.62761 ± 0.00184, P 6.4944129 ± 0.0000284 d, 278 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1265 b folded, Kepler](figures/Kepler-1265_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1265 b subtracted; 45,838 points over 79.3177 d, white noise 26160 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.958661 d | 10460 | 0.288 | 5.604 | 32 | candidate |
| 19.4279 d | 15080 | 1.16 | 5.566 | 4 | candidate |
| 1.09661 d | 5104 | 0.679 | 5.554 | 58 | candidate |
| 3.685749 d | 8916 | 0.696 | 5.379 | 17 | candidate |
| 1.443794 d | 8286 | 0.278 | 5.225 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1265 b subtracted; 64,581 points over 1459.45 d, white noise 477.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.1151 d | 599.1 | 1.09 | 7.166 | 5 | candidate |
| 44.50225 d | 272.9 | 2.49 | 6.319 | 32 | candidate |
| 10.45597 d | 143.1 | 1.81 | 5.625 | 127 | candidate |
| 3.121876 d | 138.3 | 0.558 | 5.551 | 0 |  (0 transits with data) |
| 2.950077 d | 133.5 | 0.548 | 5.469 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

