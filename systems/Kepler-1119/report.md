# Kepler-1119

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272940104 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr008381204 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1119 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 165 | folded (SNR 21.1) | — | 0.01447 +0.00041 −0.00037 | 88.85 +0.79 −1.16 | 0.241 +0.204 −0.165 | 11.84 +0.39 −0.88 | 5.288 +0.081 −0.095 | 209 +12 −11 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455692.99492 ± 0.00467, P 8.3264927 ± 0.0000923 d, 192 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1119 b folded, Kepler](figures/Kepler-1119_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1119 b subtracted; 36,400 points over 52.6541 d, white noise 31060 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.208603 d | 11300 | 0.357 | 5.535 | 24 | candidate |
| 3.314311 d | 12580 | 0.509 | 5.439 | 13 | alias |
| 6.965847 d | 14970 | 0.74 | 5.192 | 6 | candidate |
| 8.415686 d | 9134 | 1.78 | 5.024 | 6 | residue |
| 25.26275 d | 14060 | 1.94 | 4.822 | 2 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1119 b subtracted; 64,545 points over 1459.45 d, white noise 345.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.439542 d | 110 | 0.542 | 5.884 | 0 |  (0 transits with data) |
| 49.98993 d | 162.9 | 3 | 5.569 | 28 | candidate |
| 1.761773 d | 73.76 | 0.48 | 5.189 | 0 |  (0 transits with data) |
| 4.404458 d | 87.77 | 0.842 | 5.147 | 0 |  (0 transits with data) |
| 6.344083 d | 71.31 | 1.77 | 5.103 | 206 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

