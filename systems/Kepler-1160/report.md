# Kepler-1160

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158630233 | 2 | 2 min | 29,932 | 2460480 to 2460533 |
| Kepler | kplr007672097 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1160 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 18.6) | — | 0.02001 +0.00087 −0.00089 | 88.37 +0.69 −0.53 | 0.536 +0.117 −0.193 | 18.96 +1.90 −1.72 | 2.805 +0.081 −0.119 | 401 +36 −35 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455694.85911 ± 0.00217, P 7.9703325 ± 0.000041 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1160 b folded, Kepler](figures/Kepler-1160_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1160 b subtracted; 29,724 points over 53.2489 d, white noise 43940 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.74484 d | 35580 | 0.955 | 6.298 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 2.28596 d | 18560 | 0.549 | 5.688 | 16 | candidate |
| 2.312755 d | 22210 | 0.329 | 5.679 | 19 | candidate |
| 8.745088 d | 26100 | 0.997 | 5.539 | 4 | candidate (single event: one transit carries 71% of the SNR²) |
| 0.7096255 d | 12450 | 0.293 | 5.266 | 59 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1160 b subtracted; 64,559 points over 1459.45 d, white noise 543.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.88177 d | 179.3 | 0.544 | 5.675 | 0 |  (0 transits with data) |
| 4.627409 d | 146 | 0.888 | 5.42 | 0 |  (0 transits with data) |
| 10.88848 d | 175.1 | 1.33 | 5.285 | 83 | candidate |
| 1.231625 d | 124.7 | 0.289 | 5.162 | 0 |  (0 transits with data) |
| 3.188072 d | 136 | 0.612 | 5.111 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

